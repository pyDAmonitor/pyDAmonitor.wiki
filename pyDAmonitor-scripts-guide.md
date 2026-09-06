All non-notebook DA related Python codes will reside under the `scripts/` directory (except the DAmonitor class which is under the `DAmonitor/` directory).

The following guidelines are intended to maintain a consistent style across all scripts that are executed by the workflow through `drive.sh`. Scripts that are not executed by the workflow have fewer restrictions, although they are still encouraged to follow these guidelines whenever practical.

### 1. Main entry point
A script should wrap its major logic into a top-level function, which can either be called from the `if __name__ == '__main__'` block for direct command-line execution or imported and called from other Python code.

### 2. Shebang and executable permission
A script should begin with the following shebang and be made executable:
```
#!/usr/bin/env python
```
_Note1: This requirement does not apply to modules that only provide common reusable functions and are not intended to be executed directly._    
_Note2: Use `python` instead of `python3` to be consistent throughout the workflow and pyDAmonitor._

### 3. Top-level docstring
A script should start with a shebang, followed by a top-level docstring describing the purpose of the script, key implementation points, and any important notes on testing or modification.

Including authorship information is highly encouraged so that users can identify the appropriate point of contact when needed. To help prevent spam, do not include email addresses.

Keep the docstring concise while retaining critical information. Avoid unnecessary detail.    

Example:
```python
#!/usr/bin/env python
"""
Usage: math_operations.py

This module provides basic mathematical functions, including addition, subtraction, and multiplication. 
It is designed to demonstrate the formatting of Python docstrings.

Author: Elon Musk
Date: September 2026
"""
```

### 4. Working directory and input data
A script will be linked into the run directory and executed there. It should assume that all required input data are available in the current directory or its subdirectories.

- The `pyDAmonitor` workflow task is responsible for linking the script and preparing all required environment variables, input data, and directories.

- For standalone tests within pyDAmonitor, developers can use `tests/link_data.sh` to link pyDAmonitor-pre-staged fixed data into the test directory.

- For tests outside pyDAmonitor, users are responsible for linking or placing the required data in the current directory or its subdirectories.

Therefore, directory paths generally do not need to be passed to a script through command-line arguments.

### 5. Standard environment variables
Scripts should retrieve standard workflow variables directly from the environment using `os.getenv()` rather than accepting them as command-line options.

For example, a script can construct the standard pyDAmonitor run directory as:

${MY_COM_BASE}/${RUN}.${PDY}/${cyc}/pyDAmonitor/${WGF}

using values retrieved from the environment, such as `MY_COM_BASE`, `RUN`, `PDY`, `cyc`, and `WGF`

### 6. Use the `DAmonitor` class to read JEDI diagnostic files whenever practical
pyDAmonitor provies a `DAmonitor` class. It falttens the IODA file nest group/variable struture and providing direct access to commonly used metadata and variables.    

It also provides other useful functions. See [this page](https://pydamonitor.github.io/docs/notebooks/jedi_ioda.html#use-the-damonitor-class-to-process-ioda-files) for more details.

### 7. Avoid Script-Specific Modules under `scripts/`
Each Python script file under the `scripts/` directory are expected to be self-contained and not rely on extra modules (except the `DAmonitor` class). 

Exceptions may be allowed case by case when appropriate, but developers are highly encouraged to add reusable functions into the `DAmonitor` class whenever practical, so that they can be easily and consistently reused by others.

### 8. Combination and Revamp 
As pyDAmonitor evolves, some scripts may need to be combined or revamped to reflect updated needs.


 