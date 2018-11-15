# Introduction
This guide serves to allow users to be able to manually test out their code by running the following tests in [jest](https://jestjs.io/docs/en/getting-started.html).

# Structure
The tests in this application are split into **unit testing** and **integration testing** which are meant for front-end and back-end e2e testing respectively. Thus, only integration testing would require the back-end stacks to be running as elaborated below.

# Technology Utilised
Both unit and integration tests utilises [jest](https://jestjs.io/docs/en/getting-started.html) while integration tests utilise an additional tool for API fetching, [Supertest](https://github.com/visionmedia/supertest).

# Getting Started
To run the following tests, you will need nodejs v8+, mongoDB 3.4. Make sure you DO NOT have a database named **tests**.

## Unit testing (pending completion)
`npm run unit`

## Integration testing
```
$ mongod --bind_ip=$IP
$ nodemon server/
$ mongorestore --drop -d tests dump/tests
$ npm run integration
```
This is so that the database is running and that the data is restored to the original state meant for testing.
You do not have to run `mongorestore` every time you wish to perform another round of testing after the first since this command is ran automatically within the tests.

Also, you can view how the database is mutated within the tests [here](https://github.com/rootkie/react-express-js-upstars/wiki/Integration-testing-database-changelog).