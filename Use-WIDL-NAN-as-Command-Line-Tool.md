_For the difference between usage of node module and command line, please follow this link (TODO)._

WIDL-NAN can be used as a command-line tool. To do that, first you need to install it using `npm install --save-dev widl-nan` and then run it in console. You can use the command-line option `-h` to print the help message.

#Sample Web IDL
Before WIDL-NAN can actually do the work, you need to define an *.widl file, here is an `sample.widl` only for demo purpose:

```
[
Constructor
Constructor(DOMString name)
]
interface GridNode {
  attribute double power;
  readonly attribute DOMString name;

  void setup();
  void teardown();  
};
```

This Web IDL file defines an interface named `GridNode` and there is 2 constructors to construct a JavaScript object out of it. There are 2 attributes `power` & `name`, 2 methods `setup()` and `teardown()`.

# JavaScript Code Consumes the Interface

If the above interface were implemented, then you can write JavaScript like this:

```
var o = new GridNode('Windmill');
o.power = 5.0;  // Set attribute power
console.log(o.name);  // Should be 'Windmill'
o.setup();  // Calling method
o.teardown();
...
```

# Use WIDL-NAN Command-Line to Build Node.js Addon

With the `sample.widl` file on disk, you can run WIDL-NAN on it:
```
./node_modules/widl-nan/bin/widl-nan.js sample.widl --init
```
It will generate C++ source code for you, which is (almost) sufficient to be built as a Node.js addon. You can try build it using:
```
node-gyp rebuild
```
Check the console for `gyp info ok` to see if the build succeeds. If you don't have `node-gyp` currently installed, try install it using `npm install -g node-gyp`.

_For the usage of Node.js addon, please follow this link (TODO)._

_For the complete command-line options of WIDL-NAN, please follow this link (TODO)._