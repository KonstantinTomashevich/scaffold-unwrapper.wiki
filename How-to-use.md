### Script arguments
1. `input` Path to scaffold file.
2. `output`Path to write header.
3. `output` Path to write C++ object.
4. `optional` `output` Path to write Angel Script bindings *or* [ASBindGen](https://github.com/KonstantinTomashevich/as-bind-gen/) command option.
5. `optional` `output` Path to log output file. If not specified, script uses standart output instead.

### Examples
```
lua scaffold-unwrapper/Main.lua MyObject.scaffold MyObject.hpp MyObject.cpp
```
```
lua scaffold-unwrapper/Main.lua MyObject.scaffold MyObject.hpp MyObject.cpp ASBindGenCommand=ASBindGen
```
```
lua scaffold-unwrapper/Main.lua MyObject.scaffold MyObject.hpp MyObject.cpp MyObjectBindings.cpp ScaffoldUnwrapper.log
```