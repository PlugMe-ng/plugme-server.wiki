Several technologies are represented in this project. This document outlines the most significant ones.

## Server

This project is built on [Node](https://nodejs.org/), using [Express](https://expressjs.com/) as the server and [Sequelize](http://docs.sequelizejs.com/) as the ORM for communicating with the [Postgres DB](https://www.postgresql.org/).

## Authentication and Code Base Organization

Written in ES6+, [babel](https://babeljs.io/) is used for transpiling down to ES5.

[JWT](https://jwt.io/) is used for authentication. The package [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) is utilized.

[Passport](http://www.passportjs.org/) is used for user authentication.

## Style Checking and Best Practices

This project Uses [eslint](https://eslint.org/) which was configured to use [Airbnb-base](https://www.npmjs.com/package/eslint-config-airbnb-base) rules for style checking.

## Testing

This project uses [Mocha](https://mochajs.org/), [Chai](http://chaijs.com/) and [Chai-Http](http://chaijs.com/plugins/chai-http/) for testing.

## Code Documentation

This project uses [Swagger](https://swagger.io/) for API documentation.

This project uses [JsDoc](http://usejsdoc.org/) for (exportable) code comments.

## Resources

> * [Getting Started with Node, Express and Postgres Using Sequelize](https://scotch.io/tutorials/getting-started-with-node-express-and-postgres-using-sequelize)

> * [Easy Node Authentication: Setup and Local](https://scotch.io/tutorials/easy-node-authentication-setup-and-local)
> * [OAuth Login (Passport.js) Tutorial #1 - What is OAuth?](https://www.youtube.com/watch?v=sakQbeRjgwg&index=0&list=PL4cUxeGkcC9jdm7QX143aMLAqyM-jTZ2x)

> * [Postgres Guide](http://postgresguide.com/)
> * [Postgres Tutorial](http://www.postgresqltutorial.com/)  
> * [Getting Started with PostgreSQL on Mac OSX](https://www.codementor.io/engineerapart/getting-started-with-postgresql-on-mac-osx-are8jcopb)

> * [Sequelize](http://docs.sequelizejs.com/manual/index.html)

> * [Chai BDD](http://chaijs.com/api/bdd/)

> * [Swagger UI tutorial](http://idratherbewriting.com/learnapidoc/pubapis_swagger.html)
> * [swagger-jsdoc](https://github.com/Surnet/swagger-jsdoc/blob/HEAD/docs/GETTING-STARTED.md)

> * [JSDoc-Style-Guide](https://github.com/shri/JSDoc-Style-Guide)
