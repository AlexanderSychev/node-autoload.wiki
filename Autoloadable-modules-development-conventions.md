This conventions are need to correct work of package. It's a simple standard to succesfull usage of autoload.

## 1. Names of module files must follow the pattern `<basename>.auto.(js|json|node)`.

Package use special Glob pattern to find autoloadable modules in directory. If module name isn't follow this.pattern, it will node be automaticaly loaded.

Examples of names:
* `some-module.auto.js` - Javascript Module to automatic load;
* `some-config.auto.json` - JSON Document to automatic load (useful to automatic loading of some configs);
* `some-binary.auto.node` - binary Node.JS module (written by C\C++) to automatic load;

Modules with same base name will be required by standard Node.JS "require" rules.