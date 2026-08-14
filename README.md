# voice-documenter


## How to start server 

if running on NixOS:

1. cd into the project folder.
2. run ```nix-shell``
3. check if uvicorn is properly exposed by running ``` uvicorn --version ```
4. run ```uvicorn main:app```

NOTE: FastAPI will be included but when running ``` fastapi --version ```, you'll run into an error stating to " pip install "fastapi[standard]" ". Unfortunately I have yet to find a way to solve this. TODO: solve this issue

For the rest, you can use the requirements folder to install all packages

run the command 

```pip3 install -r requirements.txt```

## Bucket list of things to do

NixOS related:
    * consider using a flake.nix file over a shell.nix