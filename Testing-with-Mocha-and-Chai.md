This guide will show you how to set up minimal, yet effective testing for your project. It involves three parts:

1. The test folder
2. A test helper file
3. The test runner executable

## Installation

    $ npm install --save-dev mocha chai

## 1. The Test Folder

Create a folder `test/` in your project directory. This is where all your test files will live.

I recommend creating `test/client` and `test/server` folders as well.

## 2. The Test Helper

Create a file `test/test-helper.js`. This is a file that sets up helpers for your tests to make them shorter and easier to read.

Write the following contents in this new file:

```javascript
process.env.NODE_ENV = 'test'

// The following allows you to require files independent of
// the location of your test file.
// Example:
//  var User = require(__server + '/models/user.js')
//
global.__server = __dirname + '/../server'
global.__client = __dirname + '/../client'

// The following makes `expect` available in every test file
// without the need to require chai.
var chai = require('chai')
global.expect = chai.expect

// Here is the object you can attach any helper functions used across
// several test files.
global.TestHelper = {}
```

## 3. The Executable

Lastly, create a folder `.bin` in your project root directory. Then create a file `.bin/run-tests.sh` with the following contents:

```bash
./node_modules/.bin/mocha --recursive -r test/test-helper.js "$@"
```

Then, add the `"test"` script to your `package.json`:

```json
{
  "name": "my-project",
  // etc...
  "scripts": {
    "start": "./node_modules/.bin/nodemon server.js",
    "test": ".bin/run-tests.sh"
  }
  // etc...
}
```

This allows you to run your tests with `npm test`.

It also allows you to run a specific file. For example: `npm test test/server/models/user.js`
