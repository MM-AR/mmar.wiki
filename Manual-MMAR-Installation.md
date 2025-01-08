To install the MMAR platform manually, you can follow the following steps. However, we strongly recommend to use the single script docker installation.

## 1.1 Install Node Environment

To run the project you must install nodejs (https://nodejs.org/en/) on your machine. If you have problems during the set up of the project, try to update npm and nodejs to a recent version. Further we recommend VSCode or IntelliJ IDEA for your project.
Students can get your free IntelliJ license (https://www.jetbrains.com/de-de/community/education/#students). Then you must clone this repo to your prefered path. You must install typescript (https://www.typescriptlang.org/download) and aurelia (https://aurelia.io/docs/cli/basics#machine-setup) globally in nodejs: Look at the two links above and run the necessary commands.
```
npm install typescript -g
npm install aurelia-cli -g
```

Next you must clone all the required repositories from the project site. 
- https://github.com/MM-AR/mmar-global-data-structure
- https://github.com/MM-AR/mmar-server
- https://github.com/MM-AR/mmar-database
- https://github.com/MM-AR/mmar-modeling-client
- https://github.com/MM-AR/mmar-metamodeling-client
 
```
It is important, that all of these cloned projects are on the same level in the file system. 
We recommend, that you create a parent folder named mmar. In this folder you can then place all project folders related to the mmar project.
```
<img  src="https://github.com/MM-AR/mmar/blob/d27fdf8e5767fbfafd8223b2ee677d581a0c2e96/screenshots/mmar_folder_structure.png"  width="200" style="display: block; margin: 0 auto; border-style: solid; border-width: 5px;">
<div> <br> </div>

Next you must install the project specific node modules. The project contains four separate nodejs projects at the moment.
- https://github.com/MM-AR/mmar-global-data-structure
- https://github.com/MM-AR/mmar-server
- https://github.com/MM-AR/mmar-modeling-client
- https://github.com/MM-AR/mmar-metamodeling-client
 
To install the node dependecies navigate to each folder of the cloned repositories and run the command 
```
npm install
```
 
Each project should now contain a node_modules folder. 
After the initialization of the project folders you can begin to set up your database in the next section.

- ["Video" -> Tutorial: Node Environment Installation](https://github.com/MM-AR/mmar/blob/d27fdf8e5767fbfafd8223b2ee677d581a0c2e96/screenshots/videos/4.1_Install-Node_Environment.mp4)

## 1.2 Set up Database
You have to set up your database for the project. This can be done either locally on your computer, or on a remote server of your choice. The DB system is currently PostgreSQL (https://www.postgresql.org/about/). 

For a local intallation download and install your PostgreSQL instance v15 (https://www.postgresql.org/download/).
We recommend to create a superuser with the name "api" and the password "root" to have an easy setup. Be aware, that you should use other credentials, if you work not locally on your machine to ensure that your system is not vulnerable to attackers. PostgreSQL comes with a standard database management tool pgAdmin (https://www.pgadmin.org/). If you prefere another management tool, we recommentd DBeaver (https://dbeaver.io/).
After the installation ther already exists a standard database. We recomment to create a new database called 'api'. You can name it whatever you want, but make sure you keep the name in mind for the next steps.

In the next step we can create the databes schemas for our new database. Usually a new database has a schema called "public". If you are not familiar with PostgreSQL schemas have a look at https://www.postgresql.org/docs/current/ddl-schemas.html.

Now we are ready to install the new schemas containing the table definitions of our meta-metamodel. Before running the script make sure that the database only contains one schema called "public".
To install the latest version of the tables run the following sql script on your newly created database, e.g., in DBeaver (https://dbeaver.com/docs/wiki/SQL-Execution/):

```
mmar\mmar-database\init.sql
```

This should install all the table in the database specified in the meta-metamodel. The standard database should be empty, exept of two entries in metaobject for two standard users and some metaobjects for the standard datatypes.


<!-- ``` 
!!! Folders in the video are not up to date anymore. This is a seperate repository now. The installation procedure, however, stays similar. 
```
- ["Video" -> Local Database Server installation](https://github.com/MM-AR/mmar/blob/d27fdf8e5767fbfafd8223b2ee677d581a0c2e96/screenshots/videos/4.2.a_Local_Database_Server_installation.mp4) -->


### 1.2.1 Connection Setup for API Server

After the installation of your PostgreSQL database server/container adapt the file `\mmar\mmar-database\config\DBConfig.json` according to your database information. This config file defines the global setting for the express server to connect to the DB.

If the file does not exist, create it according to the following template and name it DBConfig.json
```
{
"user": "api",
"host": "localhost",
"database": "api",
"password": "root",
"port": 5433,
"max": 5,
"idleTimeoutMillis": 3000,
"connectionTimeoutMillis": 2000
}
```

The most important properties here are:
- "user": Make sure the user exists in your database. If you took the recommended name you should have a user called 'api'.
- "host": Normally you must not change that.
- "database": This is the name of your database. Remember your database name? Insert the name here. If you choose the recommendet name you should have a database called 'api'.
- "password": insert here the password of your database user. If you took the recommended approach you should have a user called 'api' with the password 'root'.
- "port": This is the port on which the postgresql DB is exposed. <mark>Make sure to adapt this port accordingly. Standard is 5432. Our Docker DB uses port 5433</mark>.


## 1.3 Start API Server
To start the API server go to your `\mmar\mmar-database` repo and build your project.
Start the Server by running the file: `\mmar\mmar-database\dist\index.js` or by calling `npm run start` in the `\mmar\mmar-database`.
This will start the API-Server. The server is reachable on http://localhost:8000 for http. You can change the ports as you wish in the index.ts file. If you change the ports make sure that you adapt them also in all dependent files.
To test access, call https://localhost:8001/metamodel/sceneTypes

### Authentication
The API provides a authentication module. If you want to use the browser API UI on http://yoururl:8000/docs/ page, you have to authenticate first on http://yoururl:8000/login. ([Authentication Wiki](https://github.com/MM-AR/mmar/wiki/Authentication))

## 1.4 Insert Example Data
If you arrive at this point without any errors you can insert some metamodel data into your database. If you do not want example metamodels in your database just skip this step.
In the folder "\mmar\mmar-database\documentations\example_metamodels" you have multiple .json files for example modeling languages. To insert a modeling language into the database call the API page http://localhost:8000/docs/. This will show you an UI with all the API endpoints available. Copy the JSON content from an example metamodel and open the the API endpoint called `POST /metamodel/sceneTypes`. Click on `Try out` and paste the JSON data into the text field. Hit then the `Execute` button. On successful post, you will get a return 200 code and the whole posted SceneType as return.
```
If you get a "no token provided" message, you forgot to login. -> 'http://yoururl:8000/login' -> default credentials -> user:"admin", password:"admin"
```

<!-- You can further test if your database contains an example metamodel by calling http://localhost:8000/metamodel/sceneTypes.
You should see then a big string in JSON format on your screen like in the image below.

<img  src="https://github.com/MM-AR/mmar/blob/d27fdf8e5767fbfafd8223b2ee677d581a0c2e96/screenshots/metamodel-get.png"  width="600"> -->

```
!!! Folders in the video are not up to date anymore. This is a seperate repository now. The procedure, however, stays the same. 
```
- ["Video" -> Insert Example Data](https://github.com/MM-AR/mmar/blob/d27fdf8e5767fbfafd8223b2ee677d581a0c2e96/screenshots/videos/4.4_Insert_Example_Data.mp4)

In the next steps you will learn how to start the Metamodeling Client and the Modeling Client. For the following tasks make sure that the API Server is running and the Database is set-up. Otherwise, you will not be able to use the Metamodeling Client or the Modeling Client.

## 1.5 Start Metamodeling Client
In the `\mmar\mmar-metamodeling-client` run `npm run start`. This will build your package and expose it with webpack to your localhost http://localhost:8070/. Check if you have access to http://localhost:8000/ (api server). Otherwise, the client cannot load the DB content.

In the connection to the DB works, you can sign-in with the button on the upper right corner of the window. You find the credential information in the section "Insert Example Data". As soon as you are signed-in you can work with existing metamodels or create new metamodels for the MMAR client.


## 1.6 Start Modeling Client
In the `\mmar\mmar-modeling-client` run `npm run start`. This will build your package and expose it with webpack to your localhost http://localhost:8080/. Check if you have access to http://localhost:8000/ (api server). Otherwise, the client cannot load the DB content.

<mark>Note</mark> that this is only necessary if you work locally on your machine. As soon as you expose the client to the internet, you should use a reverse proxy server, e.g., nginx to redirect secured connections with SSL certificaes to your specific ports, i.e., 8000, 8080, and 8070.

The Modeling Client uses a Sign-In form. You find the credential information in the section "Insert Example Data". Make sure that you change user credentials if you expose the environment in a public network.
After Login you should be able to use the modeling toolkit with the example metamodels loaded in the previous step, or your newly created metamodels. 