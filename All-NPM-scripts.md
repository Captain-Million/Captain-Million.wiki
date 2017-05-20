# All NPM scripts explaination

## Primary Scripts

- `npm run reset-database` creates and populates a `wms` database.
- `npm start` cleans dist (necessary) and runs dev-server with **nodemon**
- `npm run bs` clear the previous build, build the latest version of the app and start the production server

## Secondary Scripts

- `npm run update-schema` generate graphQL schema that will be used by Relay. This should be run after installation/ changes to graphQL schema
- `npm run st` cleans dist (necessary) and runs dev-server without **nodemon**, rebuilding only frontend.
- `npm run test` performs tests
- `npm run watch:test` performs tests + watches for changes
- `npm run cover` run tests once with coverage report
- `npm run check-coverage` check for 100% coverage in the last test
- `npm run lint` performs linting

## Auxilary Scripts

- `npm run clean` cleans build folder
- `npm run postinstall` update/create graphQL schema after install
- `npm run heroku-postbuild` This is invoked automatically by heroku after a successful deployment
- `npm run build` build the client side code for production
- `npm run build:server` build the server side code for production
- `npm run start:prod` starts in production