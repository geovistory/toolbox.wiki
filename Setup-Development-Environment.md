# Goal

- toolbox is running on your computer
- you can set breakpoints on client and server
- you understand how a request from client is going to server and db and back




# Installation

> Windows users: You might consider to use [WSL](https://learn.microsoft.com/en-us/windows/wsl) maybe together with the [VSCode extension](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode)

## Install node

### Install a node version manager 

We recommend using a version manager as versions change very quickly. You will likely need to switch between multiple Node.js versions based on the needs of different projects you're working on. Node Version Manager, more commonly called nvm, is the most popular way to install multiple versions of Node.js.

For Windows [in english](https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-overview), [in french](https://learn.microsoft.com/fr-fr/windows/dev-environment/javascript/nodejs-overview)

For Mac/Linux [in english](https://github.com/nvm-sh/nvm?tab=readme-ov-file##installing-and-updating)



### Install node.js versions

Install the node versions needed by toolbox server and client.

Find the required node versions for toolbox [server](https://github.com/geovistory/toolbox/blob/main/server/package.json) and [client](https://github.com/geovistory/toolbox/blob/main/client/package.json) in `{"engines": {"node": ... }}`.


Then install the two required versions, at time of writing 12.8.1 for server and 14 for client:
```bash
nvm install 12.8.1
nvm install 14
```

This installs node and npm. The npm version is bound to node version, as documented [here](https://nodejs.org/en/about/previous-releases).

## Install docker

For running the postgres database, needed to develop and test the toolbox, we recommend using docker.

[Install docker](https://docs.docker.com/engine/install/) on your machine.



## Install Visual Studio Code

We recommend to use VSCode as an IDE. This is not mandatory, but it can be useful:
- to share editor settings and extensions, e.g. for automatic code formatting.
- to share launch scripts, e.g. to compile and start the webserver

[Download](https://code.visualstudio.com/download) 

Hint: For IntellJ users, there is an [IntellJ IDEA Keybindings](https://marketplace.visualstudio.com/items?itemName=k--kato.intellij-idea-keybindings) Extension for VSCode.

  
# Start the services

## Setup dev-stack

The dev-stack provides a docker compose configuration to start all you need to launch and develop the toolbox.
(This is very helpful to deal with the complex setup with Kafka. If Kafka is dropped, the dev-stack can be simplified or dropped.)


Get the code:

```bash
git clone https://github.com/geovistory/dev-stack.git
```

Start the dev stack containers:

```bash
cd dev-stack
bash scripts/up
```

Find more documentation here: https://github.com/geovistory/dev-stack

If the stack is too heavy, choose a lightweight stack by choosing another DOCKER_COMPOSE_FILE in your .env file.

Make sure, the postgres database is running (by default on port 1110).


## Setup toolbox for development

Get the code:

```bash
git clone https://github.com/geovistory/toolbox.git
```

### Start server in development mode

Open the server folder in VSCode:

```bash 
code toolbox/server
```


Install node modules using the terminal of VSCode (in toolbox/server) 

```bash
nvm use 12.8.1 # pick the version from server/package.json

npm install # or just npm i
```

This will add a `node_modules` folder with all dependencies.

Create the .env by copying .env.example:

```bash
cp .env.example .env
```
This contains all important environment variables, as e.g. the database connection string.

Start the server by hitting `F5` or by clicking on "Launch Webserver":
 
![image](https://github.com/geovistory/toolbox/assets/10991869/1d330584-319c-49d2-b50b-bdd3d784611e)

This starts a process defined in `.vscode/launch.json` that compiles typescript and starts the start script.

In the terminal you will be asked, to choose the environment variable to read the database-connection string from.
Choose `GV_DB_REVIEW_COPY` as it should point to the database `toolbox_db` created by dev-stack (on port 1110) in your `.env` file.

The server starts.


### Start client in development mode

Open the client folder in VSCode:

```bash 
code toolbox/client
```


Install node modules using the terminal of VSCode (in toolbox/client) 

```bash
nvm use 14 # pick the version from client/package.json

npm install # or just npm i
```

This will add a `node_modules` folder with all dependencies.

Create the .env by copying .env.example:

```bash
cp .env.example .env
```

This contains all important environment variables.


```
# URL of toolbox server api
API_URL=http://localhost:3000

# URL of server hosting angular assets
ASSETS_URL=http://localhost:4200
```

Set API_URL to port `3000` in order to connect to the server running in debug mode (started above). 
(Port `1130` is the default port of toolbox server in dev-stack.)

Set ASSETS_URL to `4200` to connect to the angular server when running in development mode:

Start client

```bash
# deprecated:
npm run serve 

# or:
nx serve app-toolbox
``` 
 
This starts a process that watches the `client/src` files, compiles typescript and serves the application, be default on port `4200`.



