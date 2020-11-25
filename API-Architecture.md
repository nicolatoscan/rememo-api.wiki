# API Architecture
The application is written in TypeScript and transpiled in JavaScript. <br>
The project uses [express](https://expressjs.com/) as a framework.

## The Database
The users data are stored in a mongo database cluster.
The clusters consist of several databases:
* a production database that is used by the live demo
* a test database used by travis to run the tests, that is erased each time the tests are run
* a database for each developer to use while developing the application

The structure of the database is the following:
```
users {
    _id: ObjectId;
    username: string;
    displayName: string;
    email: string;
    password: string;
    createdOn: Date;
    lastModified: Date;
}
```

```
collections {
    _id: ObjectId,
    index: number;
    name: string;
    description: string;
    owner: string;
    languageFrom?: string;
    languageTo?: string;
    share:boolean;
    createdOn: Date;
    lastModified: Date;
    words: {
        _id: ObjectId;
        index: number;
        original: string;
        translation: string;
        languageFrom?: string;
        languageTo?: string;
    }[]
}
```

```
collection-study-state {
    _id: ObjectId
    collectionId: ObjectId;
    collectionId: ObjectId;
    userId: ObjectId;
    score: number;
    counter: number;
    lastDoneDate: Date;
    lastDoneCorrectDate: Date;
    lastDoneCorrectCounter: number;
    createdOn: Date;
    lastModified: Date;
    wordsState: {
    wordId: ObjectId;
        learned: boolean;
        score: number;
        lastDoneDate: Date;
        lastDoneCorrectDate: Date;
        lastDoneCounter: number;
        lastDoneCorrectCounter: number;
    }[]
}
```

```
tests {
    _id: ObjectId;
    ownerId?: string;
    createdOn?: Date;
    numberOfQuestions: number;
    collectionPollIds: string[];
    corrected: boolean;
    questions: {
        collectionId: string;
        wordId: string;
        question: string;
        correct?: string;
        answer?: string;
        result?: boolean;
    }[];
}
```

## Repository Structure
The repository is structured as follows:
```
.
├── source                  # Express application
│   ├── api/v1              # Version 1 of the API
│   │   ├── models          # Definition of Database structure and validation
│   │   ├── routers         # Handles API endpoints
│   │   └── services        # Handles Database connection and data retrieval
│   ├── helpers             # General function shared by all the version of the API
│   ├── lang                # Language strings object
|   ├── app.ts              # Express Application
|   └── index.ts            # Application entrypoint
│
├── test                    # Test
│   ├── mocha               # Mocha test files (folder structure mirrors source)
│   └── postman             # Postman exported JSONs
│
├── .env                    # Environment variables
├── .env.test               # Test environment variables
├── .eslintrc.js            # Linting configuration
├── .travis.yml             # Travis configuration
├── Dockerfile              # Docker configuration
├── LICENSE                 # LICENSE
├── README.md               # README.md
├── swagger.yaml            # Apiary documentation
└── tsconfig.json           # Typescript configuration
```

### Versioning
For now, the application consists only of one version in the `source/api/v1` folder, but another version can be added there. <br>
Every version shares the same helpers and lang files, while models, routers and services are different for each version.

### Helpers
Helpers are functions shared between versions. <br>
The database helper handles database connection and database or collection retrieval. <br>
The auth helper handles the user authentication as described in the Authentication section below.

### Models
Models handles object structure and parsing and consists of:
* Interfaces that mirrors the database structure
* Functions that parse user query to database object
* Functions that validate user query
* Interfaces of data transfer objects to allow communication between services, routers and the user

### Services
Services are functions that manage the access to the database and retrieve the data needed by the routers. <br>
Services are unaware of the http request and response and cannot be called directly by the user, but only by routers.

### Routers
Routers manage the url structure and expose the API endpoint to the user. <br>
Routers do not comunicate with the database, but only high level function like the services.

### Mocha Test
The `test/mocha` folder mirrors the source `folder` structure and contains the suite tests for the individual functions.

### Postman test
The `test/postman` folder contains JSONs exported by Postman rappresenting the E2E tests and the enviroment variables used by those tests.

## Authorization
To authenticate users jwt are used. <bt>
The `/auth/login` and `/auth/signup` endpoint are the only endpoint the do not need authentication to be used. When called with the right credential a jwt is created and returned in the Authorization header and body of the response. <br>
Any other endpoints require a valid jwt in the Authorization header of the request.

## CI
### Travis
[![Build Status](https://travis-ci.org/nicolatoscan/rememo-api.svg?branch=main)](https://travis-ci.org/nicolatoscan/rememo-api) <br>
Travis is linked to the repository and runs the tests on each commit. <br>
A docker container is created by travis to run postaman tests against some endpoints. <br>
Travis result can be seen at https://travis-ci.org/github/nicolatoscan/rememo-api

### Heroku
Heruku is linked to the repository and builds and host the application on each commit at: https://rememo-api.herokuapp.com/

### Docker hub
Docker Hub is linked to the repository and builds an updated version of the project docker image that is available at: https://hub.docker.com/r/nicolatoscan/rememo-api

## Environment
To run the application several environment variables are needed:
* `PORT`: port on which the api are exposed
* `DEFAULT_DB`: database where all the data will be saved
* `MONGODB_CONNECTION_STRING`: mongodb connection string
* `TOKEN_SECRET`: secret used to generate the jwt token
* `CRYPTO_SECRET`: secret used to generate the users passwords
You can better understand how to set-up your variables on the "How to demo on your machine" section in the README.md file

## npm scripts
The application comes with several npm scripts:
* `npm run serve` - Transpile and run the application in one command
* `npm run start` - Start the application from the transpiled file
* `npm run serve:test` - Transpile and run the application in one command using the `.env.test` variables
* `npm run start:test` - Start the application from the transpiled file using the `.env.test` variables
* `npm run transpile` - Transpile the typescript file to javascript
* `npm run start:test` - Run all the tests
* `npm run test:postman` - Run the Postman tests
* `npm run test:mocha:start` - Run the Mocha tests
* `npm run test:mocha:serve` - Transpile and run the Mocha tests
* `npm run test` - Transpile the application and run all the tests