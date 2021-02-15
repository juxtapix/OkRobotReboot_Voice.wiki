# Node.js quick start

## Intro

Not to be confused with running (vanilla or plain) Javascript with HTML and CSS on a browser, `Node.js projects` are capable to be executed locally on your computer, within the `Node.js runtime environment`. Usually a local Node.js project can be ran as a local application (via the `Terminal`), while a remote Node.js project is a (backend) service living on a server.

To run and develop `Node.js` projects locally, you will need to install the `runtime environment` on your computer.

## Installation

The easiest way to install `Node.js` is to get it from their [official website](https://nodejs.org/en/). You're recommended to install the "LTS" version, unless you're curious about testing latest features.

Follow the steps and get it installed.

For Mac users, fire up `Terminal`. For Windows users, use `PowerShell` or `Command Prompt` and run

``` bash
node --version
# you will see your node version number below, if not you will need to try re-installing it
# v14.15.5

npm --version
# 6.14.11
```

## To run code

``` bash
cd Path/to/the/file
node filename.js
```

## NPM (Node Package Manager)

As self-explantory as it is, `NPM` is here to manage (install/uninstall/update) packages that is needed for your Node.js projects. A package manager is similar to a library manager. Leveraging `objects` and `functions` from additional pacakges/libraries/modules can be very useful for you to code less but achieve more.

If you are starting off from a **existing** Node.js project, at the top of the `filename.js`, you might see

``` js
// for instance
const WebSocket = require('ws');
// or
var WebSocket = require('ws');
```

If you see an error when you are trying to run the code.

``` js
Error: Cannot find module 'ws'
```

It means you're missing a required package for you project. Whenever you see `require('packagename')`, it implies that the code is using an external `module` called "packagename". You will need to install the missing pacakges into your working directory/folder so that your `node.js` code can refer to them. So in the `Terminal` (Mac) or `Command Prompt`/`PowerShell` (Windows), run

``` bash
# for instance
npm install ws
```

And you should see a new folder called `node_modules` appears in your working directory. Now you will have no problem running the code.

## Author
by [Jason Tse](https://github.com/jasontsemf/), Graduate Assistant - IMA_OkRobotReboot_2021, 02/14/2021