# Interaction Handler

The interaction handler processes the mouse clicks on the 3D canvas of the Modeling Client ([mmar-modeling-client](https://github.com/MM-AR/mmar-modeling-client), `src/engine/interaction-handler.ts`). Its method `onDocumentMouseDown` is registered as the `pointerdown` listener of the canvas. Depending on the current mode of the canvas, it selects objects, creates class instances, draws relations, or runs simulation buttons.

(The Metamodeling Client has an interaction handler of its own, which only sets up the raycaster for the VizRep preview.)

## Modes

The current mode is held by the `GlobalStateObject`. The user switches it with the palette (clicking a class or a relation class) and the `Simulation` menu, and the interaction handler switches it on certain clicks.

| # | Mode | A click on the canvas… |
|---|---|---|
| 0 | `SelectionMode` | selects an object, attaches the transform controls (left click = translate, right click = scale, middle click = rotate, in 3D only) and shows its attributes. A click on empty space switches to `ViewMode`. |
| 1 | `ViewMode` | only moves the camera. A click on an object switches to `SelectionMode`. |
| 2 | `DrawingMode` | creates an instance of the class selected in the palette at the clicked position, including its ports and attributes. |
| 3 | `DrawingModeRelationClass` | draws a relation: the first click on an object starts it, clicks on empty space add bendpoints, and a click on a second object finishes it. A right click cancels it. |
| 4 | `SimulationMode` | runs the simulation function of the clicked button (see [VizRep](https://github.com/MM-AR/mmar/wiki/home/VizRep#button)). |

Entering a mode always clears the current selection. A right click generally returns to `ViewMode`.

## Dispatching a Click

Every click is processed completely before the next one starts. It runs in the same exclusive lane (`runExclusive`) as the drawing passes that are triggered by changes of other users in real-time collaboration, so that such a change cannot interrupt a relation the user is currently drawing.

```mermaid
sequenceDiagram
    actor User
    participant IH as InteractionHandler
    participant Lock as DrawLock
    participant GSO as GlobalStateObject
    participant GO as GlobalObject
    participant Ray as RayHelper

    User->>IH: onDocumentMouseDown(event)
    IH->>Lock: runExclusive(dispatchMouseDown)
    Lock->>IH: dispatchMouseDown(event)
    IH->>GO: get transformControls.dragging
    IH->>GSO: getState()
    IH->>Ray: shootRay(event)
    Ray-->>GO: set raycaster
    alt ViewMode
        IH->>IH: onViewMode()
    end
    alt SelectionMode and not dragging
        IH->>IH: onSelectionMode()
    else SelectionMode and dragging
        IH->>IH: log("dragging")
    else DrawingMode
        IH->>IH: onDrawingMode()
    else DrawingModeRelationClass
        IH->>IH: onDrawingModeRelationclass()
    else SimulationMode
        IH->>IH: onSimulationMode()
    end
```

Note that a click in `ViewMode` that hits an object switches to `SelectionMode`, and the same click is then processed by `onSelectionMode()`, i.e., it selects the object.

## View Mode

```mermaid
sequenceDiagram
    participant IH as InteractionHandler
    participant GO as GlobalObject
    participant GSO as GlobalStateObject
    participant Log as Logger

    IH->>GO: transformControls.detach()
    IH->>GO: raycaster.intersectObjects(dragObjects)
    alt object intersected
        IH->>GSO: setState(SelectionMode)
    else no object intersected
        IH->>Log: log("Please select an object")
    end
```

## Selection Mode

```mermaid
sequenceDiagram
    participant IH as InteractionHandler
    participant GO as GlobalObject
    participant GSel as GlobalSelectedObject
    participant IU as InstanceUtility
    participant Store as SelectionStore
    participant Bus as EventBus
    participant GSO as GlobalStateObject

    alt left click
        IH->>GO: transformControls.setMode("translate")
    else right click
        IH->>GO: transformControls.setMode("scale")
    else middle click (3D only)
        IH->>GO: transformControls.setMode("rotate")
    end
    IH->>GO: raycaster.intersectObjects(dragObjects)
    alt object intersected
        IH->>IH: selectObject(object)
        IH->>GSel: setObject(object)
        IH->>GO: transformControls.attach(object)
        IH->>IU: getClassInstance(uuid)
        IH->>IU: getPortInstance(uuid)
        opt neither class nor port instance
            IH->>IU: getTabContextSceneInstance()
            Note over IH: look up the relationclass instance
        end
        IH->>GSel: setSelectedInstance(instance)
        IH->>Store: setSelection(uuid, type)
        IH->>Bus: publish("removeAttributeGui")
        IH->>Bus: publish("updateAttributeGui") after 10 ms
    else no object intersected
        IH->>GSel: removeObject()
        IH->>GSO: setState(ViewMode)
        IH->>Store: clearSelection()
        IH->>Bus: publish("removeAttributeGui")
    end
```

The same `selectObject()` routine is used by `selectInstanceByUuid(uuid)`, which selects an object from the model tree panel as if the user had clicked it on the canvas and can optionally move the camera to it.

## Drawing Mode

Only a left click creates an instance. A right click returns to `ViewMode`.

```mermaid
sequenceDiagram
    participant IH as InteractionHandler
    participant GO as GlobalObject
    participant GCO as GlobalClassObject
    participant ICH as InstanceCreationHandler
    participant MU as MetaUtility
    participant GC as GraphicContext
    participant Collab as Collaboration
    participant Bus as EventBus
    participant GSO as GlobalStateObject

    IH->>GO: raycaster.intersectObjects(dragObjects + plane)
    alt left click with intersection
        IH->>GCO: getSelectedClassUUID()
        Note over IH: position of the plane intersection, rounded to 0.1
        IH->>ICH: createClassInstance(uuid, x, y, z, metaclass)
        IH->>MU: parseMetaFunction(VizRep)
        IH->>GC: resetInstance()
        IH->>GC: runVizRepFunction(function)
        IH->>GC: drawVizRep(position, classInstance)
        loop for each port instance of the class instance
            IH->>MU: getMetaPort(uuid_port)
            IH->>MU: parseMetaFunction(port VizRep)
            IH->>GC: runVizRepFunction() on a new GraphicContext
            IH->>GC: drawVizRepPort()
            IH->>GC: attachPort(port object, class object)
        end
        IH->>GO: mark scene for auto-save
        IH->>Collab: publishLocalChange(add_class_instance)
        IH->>Bus: publish("historyRecord")
    else right click
        IH->>GSO: setState(ViewMode)
    end
```

The change is published to the other users of a shared scene and recorded as undo step only after all ports and attributes of the new instance exist.

## Drawing Mode for Relation Classes

A relation is drawn with several clicks. The line that is currently drawn is the *active line* of the `GlobalStateObject`.

```mermaid
sequenceDiagram
    participant IH as InteractionHandler
    participant GO as GlobalObject
    participant CC as ConsistencyChecker
    participant ICH as InstanceCreationHandler
    participant GC as GraphicContext
    participant GSO as GlobalStateObject
    participant DH as DeletionHandler
    participant Collab as Collaboration
    participant Bus as EventBus

    IH->>GO: raycaster.intersectObjects(dragObjects)
    alt left click on an object, no active line (start)
        IH->>CC: checkStartPoint(relationclass, class or port instance)
        alt not allowed
            Note over IH: log and stop
        else allowed
            IH->>ICH: createRelationclassInstance()
            IH->>ICH: createRoleInstance("from")
            IH->>GC: runVizRepFunction(relation VizRep)
            IH->>GC: drawVizRep_rel()
            GC-->>IH: line
            IH->>GSO: setActiveStateLine(line)
            IH->>ICH: addPointToClassInstance(start object, mouse pointer)
        end
    else left click on empty space, active line (bendpoint)
        IH->>ICH: createBendpointInstance(position, bendpoint class)
        IH->>ICH: addLinePoint(line, position, bendpoint)
        IH->>Collab: publishLocalChange(add_class_instance)
    else left click on an object, active line (end)
        IH->>CC: checkEndPoint(relationclass, class or port instance)
        alt not allowed
            Note over IH: log and stop
        else allowed
            IH->>ICH: addLastLinePoint(line, end object)
            IH->>GSO: clear active line
            IH->>ICH: createRoleInstance("to")
            IH->>GO: mark scene for auto-save
            IH->>Collab: publishLocalChange(add_relation_class_instance)
            IH->>Bus: publish("historyRecord")
        end
    else right click, no active line
        IH->>GSO: setState(ViewMode)
    else right click, active line (cancel)
        IH->>DH: deleteRelationclassInstance(relation in creation)
        IH->>GSO: setState(DrawingModeRelationClass)
    end
```

Whether a relation may start or end at an object is checked against the roles of the relation class in the metamodel. The bendpoints are sent to the other users of a shared scene as soon as they are created, but the relation itself is only sent, and recorded as one undo step, once both ends are set.

## Simulation Mode

```mermaid
sequenceDiagram
    participant IH as InteractionHandler
    participant GO as GlobalObject
    participant IU as InstanceUtility
    participant SU as SimulationUtility

    IH->>GO: raycaster.intersectObjects(buttonObjects)
    alt left click on a button
        IH->>IU: getAnyInstance(button.parent.uuid)
        IH->>SU: runSimulationFunction(button code, parent instance)
    end
```

The simulation function of the button receives the expression utility and the instance the button belongs to (see [Expressions](https://github.com/MM-AR/mmar/wiki/home/Expressions)).
