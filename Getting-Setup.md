Oh boy, the hurdle that has consistently kept me from diving into Python! Here's my attempt at getting Python installed, the VSCode IDE up and running, a GitHub repository created & cloned locally, and a virtual environment setup for working through

## Installations:

1. Open a Terminal window (just a normal Terminal window on your Mac)
2. Download Homebrew (a package management system), which we’ll use to install Python: Go to https://brew.sh/, then copy the code code under “Install Homebrew”. Paste into your Terminal and click `return`.

**Note:** you may already have homebrew installed — you can check by running brew help in your Terminal. If there’s an output, Homebrew is installed, if not, you’ll get a `command not found`

3. Install Python using Homebrew by typing `brew install python3` into your Terminal 
4. Download the VSCode IDE at https://code.visualstudio.com/download
5. Install the Python VSCode extension by clicking on the green “Install” button here https://marketplace.visualstudio.com/items?itemName=ms-python.python
6. Install [`pip`](https://pypi.org/project/pip/) if necessary (it was already installed for me; check by running `pip --version` in Terminal) — explore the [pip documentation](https://pip.pypa.io/en/stable/installation/) for more information

## Create a project repository:

1. Go to [github.com](http://github.com/) and create a new repository — I called mine `carpentries-python-ecology`
2. In VSCode, open a Terminal (Terminal > New Terminal), `cd` to where you’d like to clone your repository to (I’m saving mine to `~git/Python/`), then type `git clone <URL>` to clone repo

## Create a `requirements.txt` file:

1. Inside your newly cloned repo, use `touch requirements.txt` to create a `requirements.text file` — this is where we’ll add all packages that we want to install to our virtual environment (for reproducibility)

2. To edit `requirements.txt` from the Terminal, use [nano](https://www.nano-editor.org/) (a simple text editor) — do this by typing `nano requirements.text`, then adding the following:

```
jupyter
pandas
numpy
matplotlib
plotnine
```

3. To save and quit, press `control` + `X` then `return`
4. Now add (`git add .`), commit (`git commit -m "message"`) and push (`git push`) this file to GitHub

## Setup your virtual environment:

**Note:** This resource has been really helpful: https://www.freecodecamp.org/news/how-to-setup-virtual-environments-in-python/ and most of the following comes from here!

1. If necessary, install the `virtualenv` library by running `pip install virtualenv` in the Terminal
2. In your Terminal, create a new project folder, `cd` to the project folder in your Terminal, and run the following command: `python<version> -m venv <virtual-environment-name>` — mine looked like this: `python3 -m venv carpe`. You should now see a new folder in your project folder with the name you gave your virtual environment (mine is `/carpe`)
3. Activate your environment by running `source carpe/bin/activate` (you should now see `(carpe)` at the start of your line in the Terminal)
4. Check to see which packages are installed in your venv by running `pip list` — you should see only 2 packages: `pip` and `setuptools`
5. Install packages from `requirements.txt` by running `pip install -r requirements.txt` — after, run `pip list` again and see that there are lots of new packages!
6. the above resource recommends adding your env/ folder to your .gitignore since it should be easily replciated in any environment using `requirements.txt`  — create by typing `touch .gitignore` then use nano to add `carpe/`; save, add, commit, push
7. To deactivate an environment, type `deactivate`