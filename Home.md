# Preview

[master branch live](http://captain-million.herokuapp.com/)

[develop branch live](http://dev-captain-million.herokuapp.com/)

## Development notes

[[All NPM scripts|All-NPM-scripts]]

### CRLF/LF issues on Windows

ESLint settings don't allow CRLF line endings in our code. Use`git config --global core.autocrlf false` to configure Git to keep original LF line endings. Clone again, if necessary.

## Managing project dependencies

[[Dependencies explaination|Dependencies]]

There is **David** cli tool to see if an update is necessary.

- `npm i -g david` installs globally
- `david` in project directory shows a report (for current branch)
