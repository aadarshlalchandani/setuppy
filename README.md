<a href="https://www.buymeacoffee.com/aadarshlalchandani"><img src="https://img.buymeacoffee.com/button-api/?text=Buy me a coffee&emoji=☕&slug=aadarshlalchandani&button_colour=5F7FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00" /></a>&nbsp;&nbsp;&nbsp;<a href="https://www.producthunt.com/posts/setuppy?embed=true&utm_source=badge-featured&utm_medium=badge&utm_souce=badge-setuppy" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=851410&theme=light&t=1738843824699" alt="setuppy - Python&#0032;Project&#0032;Kickstarter&#0032;Template | Product Hunt" style="width: 250px; height: 54px;" width="250" height="54" /></a>

# `setuppy`

![setuppy release (latest by date)](https://img.shields.io/github/v/release/aadarshlalchandani/setuppy?style=flat-square&color=blue&label=Release)
![setuppy downloads](https://img.shields.io/github/downloads/aadarshlalchandani/setuppy/total?color=success&label=Downloads)
![License](https://img.shields.io/badge/License-GNU%20GPL%203.0-orange.svg)

## `setuppy` will create:

- Virtual Environment (`env/`)
- `.env` file to store environment variables
- Directory to store Execution Logs (`logs/`)
- Python Project Skeleton (`src/`)
- `utils/` module in `src/`
  > The `utils` module has annotations and environment variables ready to use
- `requirements.txt` with basic lightweight contents
  
  - ```txt
    coverage
    pytest
    pylint
    requests
    psutil
    pydantic
    pydantic-settings
    ```

- `.gitignore` with necessary contents

  - ```ini
    env/
    venv/
    *.log
    *.out
    __pycache__/
    .env
    .venv
    .vscode
    test.py
    ```

- `Dockerfile` as basic containerization of the project
- `docker.compose.yml` to build and run the docker project
- `README.md` with the base instructions
- `main.py` with basic implementation and usage of the src modules
- `setup.sh` to setup your files in the root directory
- `run.sh` to run your files in the root directory
  > `run.sh` will activate the virtual environment and run the program, storing the execution logs to the specified path
- If used with the `api` flag, it will create the following files:
  - `rest_api` module
  - `limits` module for rate limiting
  - `api.py` file in parent directory to run the uvicorn server
  - api security file
  - api logging file
  - update the `.env` file as per API variables
- If used with the `caching` flag, it will create the following files:
  - `server_cache` module
  - `redis` module
  - `src/rest_api/api.py` gets updated with caching on endpoints as an example
  - `local_cache` module decorator similar to that of `redis` module
  - update the `.env` file as per Caching variables
- Lastly, it removes nested `__pycache__` directories from the project.
- [This script](https://gist.github.com/aadarshlalchandani/b737e77a480a70a4755267dd81f82a68#file-setup-sh) is run into your project directory upon running `setuppy`
- You can take a look  the files to be created [here](https://github.com/aadarshlalchandani/setuppy/tree/main/setuppy-template-files)

## Single command setup in Ubuntu

> This setup requires to be run with `sudo` as it makes changes to the `/etc/bash.bashrc` file.

```bash
wget https://github.com/aadarshlalchandani/setuppy/releases/download/v0.1.3/setuppy.deb  >/dev/null 2>&1 && sudo apt install ./setuppy.deb && rm setuppy.deb
```

<details>

<summary>
<h2 style="display: inline;">
Manual Setup
</h2>
</summary>

### Open bashrc file to add command alias

```bash
sudo nano /etc/bash.bashrc
```

### Add these lines to the end of file

```bash
## credits: aadarshlalchandani/setuppy
alias setuppy='rm -rf ~/.wget-hsts && wget -q -O - https://gist.github.com/aadarshlalchandani/b737e77a480a70a4755267dd81f82a68/raw | bash -s --'
alias aaresetpy='rm -rf ~/.wget-hsts && wget -q -O - https://gist.github.com/aadarshlalchandani/b737e77a480a70a4755267dd81f82a68/raw | bash -s -- reset'
```

### Reopen the terminal

Your commands are now ready to be used!

</details>

# Usage

#### Setup (install/re-install dependencies) your Python Project

```bash
setuppy
```

#### Project Template with FastAPI

```bash
setuppy api
setuppy caching
setuppy api caching
```

#### Reset your Python Project

```bash
aaresetpy
aaresetpy api
aaresetpy api caching
```

OR

```bash
setuppy reset
setuppy reset api
setuppy reset api caching
```

> `caching` flag, during initial setup (in presence of `reset` flag), will only work in presence of `api` flag for obvious reasons.  
> You can call `setuppy caching` without `api` once you have `rest_api` module in `src/`

# Remove `setuppy` from ubuntu

```bash
sudo apt remove setuppy -y
```

[Reference](https://askubuntu.com/a/986053)
