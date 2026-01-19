
# Instructions for starting a new project or after cloning a project to a machince for the first time

**Ensure uv is installed**
Check:
'''
uv --version
'''

### macOS/RHEL

```
curl -LsSf https://astral.sh/uv/install.sh | sh
```
**restart shell**

### Windows
Open PowerShell (not Command Prompt).

Run:

``` powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
Close and reopen PowerShell (or your terminal).
Verify:
```
uv --version
```
### Create the Python virtual environment (platform agnostic)
VS code Terminal:
```
uv venv
```
## Activate the environment

### macOS/RHEL
VS code Terminal:
```
source .venv/bin/activate   
```

 ### Windows
 VS code Terminal:
```
.venv\Scripts\activate
```
### Install dependencies
VS code Terminal:
```
uv pip install -r requirements.txt
```

**The kernal name will be the same as the project name**
