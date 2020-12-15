# How to demo

## API Live demo
A live demo of the APIs is available at https://rememo-api.herokuapp.com/

## API documentation
API documentation available at https://rememoapi.docs.apiary.io/

## How to demo on your machine
Make sure you have installed [Node.js](https://nodejs.org/en/).<br>
This project was developed with Node v15 and tested on Ubuntu and Windows.

Clone the repository on your machine.
```bash
git clone https://github.com/nicolatoscan/rememo-api.git
```

Inside the `rememo-api` folder install the necessary dependencies and transpile the typescript .
```bash
npm install
```

Create a file called `.env` using the `.env.example` template file.<br>
You can create a similar file called `.env.test` that will be used during tests.<br>
IMPORTANT! The content of the DEFAULT_DB in the `.env.test` will be wiped every time the tests are run.<br>
Here's an example of a `.env` or `.env.test` file.

`.env`
```
PORT=3000
DEFAULT_DB=rememo
MONGODB_CONNECTION_STRING=<insert-your-connection-string>
TOKEN_SECRET=<a-token-secret>
CRYPTO_SECRET=<crypto-secret>
```
`.env.test`
```
PORT=4000
DEFAULT_DB=rememo-test
MONGODB_CONNECTION_STRING=<insert-your-connection-string>
TOKEN_SECRET=<a-token-secret>
CRYPTO_SECRET=<crypto-secret>
```

Initialize your database:
```bash
npm run init-database
```

Run the application:
```bash
npm run start
```

## Run with docker
From the repository a docker image is automatically created using `Dockerfile`.<br>
The project can be run in a docker container using the same `.env` described before with:
```bash
docker run -p 3000:3000 --env-file ./.env nicolatoscan/rememo-api
```


## Web App Local Demo
Make sure you have installed [Node.js](https://nodejs.org/en/).<br>
This project was developed with Node v15 and tested on Ubuntu and Windows.

Clone the repository on your machine.
```bash
git clone https://github.com/nicolatoscan/rememo-api.git
```

Inside the `rememo-webapp` folder install the necessary dependencies
```bash
npm install
```

Create a file called `.env` using the `.env.example` template file where you can define the API endpoint.<br>
```
VUE_APP_API_HOST=<your-api-endpoint>
```
You can use a public avaiable endpoint at https://rememo-api.herokuapp.com/<br>
Or you can compile and run it on you machine followig the istruction at https://github.com/nicolatoscan/rememo-api


Now you can ompiles and hot-reloads for development
```
npm run serve
```

Or compiles and minifies for production
```
npm run build
```