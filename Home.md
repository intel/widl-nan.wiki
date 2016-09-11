# What is WIDL-NAN

## Purpose

WIDL-NAN enables developers to write a Node.js addon with least knowledge to Node.js addon development.

With this WIDL-NAN tool, developers can work out a Node.js addon using pure C++ to work in problem domain, with least knowledge of [v8](https://developers.google.com/v8/), [Node.js](https://nodejs.org/) & [NAN](https://github.com/nodejs/nan). To achieve that, developers are supposed to define the API exposed in Node.js environment in [Web IDL](https://heycam.github.io/webidl/) language.

## Typical Use Case

- If you're a C++ developer, and you want your C++ API to be exposed in Node.js environment.
- Or if you're a Node.js developer, and you have to write something in C++ because it can't be done in pure JavaScript.
- If you're not familiar with v8 or Nan
- If you don't want to write many lines in NAN notation for every single API in your Node.js addon

Then you might benefit from this WIDL-NAN tool.

# Getting Started with WIDL-NAN

## Use WIDL-NAN as a node module

## Use WIDL-NAN as command-line tool

# WIDL-NAN Feature List

`WIDL-NAN` tool only supports a practical subset of WebIDL language. A complete list of supported features can be found in [Feature List](https://github.com/01org/widl-nan/wiki/Feature-List)

# Design Principles




