# Dependencies

## App

## Client

- react
- react-dom": "^15.1.0",
- react-helmet": "^5.0.2",
- react-redux": "^5.0.3",
- react-relay": "0.10.0",
- react-router": "^4.0.0",
- react-router-dom": "^4.0.0",


## Server

- express
- express-graphql
- graphql
- mongoose
- compression
- `cuid` used somehow in `user.spec.js` or `user.js`
- `body-parser` for request body

## Dev-time dependencies

- cross-env
- nodemon

### Tests

- `ava` for the joy of testing
- `prop-types` for React in dev env
- `enzyme` for testing react components
- `react-test-renderer` for testing react components
- `mock-css-modules` for testing react components
- `supertest` for testing graphql
- `mockgoose` for testing mongoose
- `nyc` for code coverage


### ESLINT-related

- eslint
- eslint-config-airbnb
- eslint-plugin-ava
- eslint-plugin-import,
- eslint-plugin-jsx-a11y
- eslint-plugin-react

### Babel-related

- babel-core
- babel-polyfill
- babel-register
- babel-relay-plugin
- babel-eslint
- babel-loader
- babel-plugin-transform-react-constant-elements
- babel-plugin-transform-react-remove-prop-types
- babel-plugin-webpack-loaders
- babel-preset-es2015
- babel-preset-es2015-native-modules
- babel-preset-react
- babel-preset-react-optimize
- babel-preset-stage-0

### Webpack-related

- webpack
- webpack-dev-middleware
- webpack-externals-plugin
- webpack-hot-middleware
- webpack-manifest-plugin
- react-hot-loader
- file-loader
- json-loader
- url-loader
- html-webpack-plugin

### CSS-related

- css-loader
- style-loader
- extract-text-webpack-plugin
- css-modules-require-hook
- cssnano
- `classnames` combines classnames
- postcss-cssnext
- postcss-focus
- postcss-loader
- postcss-reporter

## BS

### Think if we can delete this

- chunk-manifest-webpack-plugin **need to check if manifest is in use**
- copy-webpack-plugin **not in use in configs**
- rimraf **replace with clean-webpack to clean up npm scripts**
- react-addons-test-utils **after react fixes**

### Still not in use

- redux
- redux-devtools
- redux-devtools-dock-monitor
- redux-devtools-log-monitor
- redux-thunk
- redux-ava


### Undefined

- eventsource-polyfill
- pre-commit
- nock
