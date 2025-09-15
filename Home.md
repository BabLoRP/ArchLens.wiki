# Code documentation

## `core` folder

In the core folder there are three files:

1. `bt_file.py` - a representation of a file in the system, wherefrom Astroid can read the imports of the file (in the function `get_imported_modules`)
2. `bt_module.py` - a representation of a module in the system
3. `bt_graph.py` - the whole file tree, where modules are found*, and then their dependencies

*NOTE: Only folders with a file called `__init.py__` are counted as a module.