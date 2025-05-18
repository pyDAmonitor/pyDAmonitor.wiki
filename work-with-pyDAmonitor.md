### 1. init.sh
After cloning pyDAmonitor, one is expected to run `ush/init.sh` to perform some housekeeping tasks (e.g., linking fix files, setting up a pre-commit hook, etc).  
This step is critical for using pyDAmonitor correctly.

### 2. Load the `bokeh` Python environment
```
source ush/load_bokeh.sh
```
### 3. Clean up notebooks before doing git commits
As we know, notebooks may contain figures, cell outputs, etc, which are temporary data and are not expected to be tracked by the repo.  
One will need to run the following command to clean up notebooks before doing git commits:
```
ush/clean_notebooks.py <file_name|dir_name>
```
### 4. Check and modify Python scripts to be compliant with the PEP8 Python code norms:
```
ush/linter_pythonmodify.sh <file_name|dir_name>
ush/linter_pythoncheck.sh <file_name|dir_name>
```
### 5. Directories
pyDAmonitor provides a unified package called `DAmonitor`.
e.g.
```
from DAmonitor.shapes import coast_lines, state_lines, county_lines
from DAmonitor.mpas import hslice_contour, vslice_contour
```
Besides this unified package, pyDAmonitor provides regular standalone scripts/notebooks under `contrib/`  

If a Python script/notebook imports `DAmonitor`, then it is expected to be put under `batch/` or `notebooks/` respectively;  

If a Python script/notebook does not import DAmonitor, then it is expected to be put under `contrib/`.

### 6. Add plots or stats to [`Show and Tell`](https://github.com/NOAA-GSL/pyDAmonitor/discussions/categories/show-and-tell)
It is great if one can add example plots/stats into the [`Show and Tell`](https://github.com/NOAA-GSL/pyDAmonitor/discussions/categories/show-and-tell) forum (especially for standalone scripts which don't import DAmonitor) so that other users can check, discuss and reuse the codes
