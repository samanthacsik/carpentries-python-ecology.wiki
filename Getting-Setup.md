Oh boy, the hurdle that has consistently kept me from diving into Python! Here's my attempt at getting Python installed, the VS Code IDE up and running, a GitHub repository created & cloned locally, and a virtual environment setup for working through the Carpentries [Data Analysis and Visualization in Python for Ecologists](https://datacarpentry.org/python-ecology-lesson/index.html) workshop materials with NCEAS folks (August 2023 - TBD). 

# Part 1: Installations:

Once all this is setup, you *shouldn't* need to do it again...hopefully?

## i. Install Python3
1. Open a Terminal window (just a normal Terminal window on your Mac)
2. Download Homebrew (a package management system), which we’ll use to install Python: Go to https://brew.sh/, then copy the code code under “Install Homebrew”. Paste into your Terminal and click `return`.

**Note:** you may already have homebrew installed — you can check by running `brew help` in your Terminal. If there’s an output, Homebrew is installed, if not, you’ll get a `command not found`

3. Install Python using Homebrew by typing `brew install python3` into your Terminal 

## ii. Install VS Code

4. Download the VS Code IDE at https://code.visualstudio.com/download, then install
5. Install the Python VS Code extension by clicking on the green “Install” button here https://marketplace.visualstudio.com/items?itemName=ms-python.python 

## iii. Install pip (a package manager/installer)

6. Install [`pip`](https://pypi.org/project/pip/) if necessary (it was already installed for me; check by running `pip --version` in Terminal) — explore the [pip documentation](https://pip.pypa.io/en/stable/installation/) for more information

# Part 2: Create a project repository:

1. Go to [github.com](http://github.com/) and create a new repository — I called mine `carpentries-python-ecology`
2. In VS Code, open a Terminal (Terminal > New Terminal), `cd` to where you’d like to clone your repository to (I’m saving mine to `~git/Python/`), then type `git clone <URL>` to clone repo

# Part 3. Create a `requirements.txt` file inside your project's repository:

What is this? From the [pip documentation](https://pip.pypa.io/en/stable/reference/requirements-file-format/):
>Requirements files serve as a list of items to be installed by pip, when using [pip install](https://pip.pypa.io/en/stable/cli/pip_install/#pip-install). Files that use this format are often called “pip requirements.txt files”, since requirements.txt is usually what these files are named (although, that is not a requirement).

Why create one? From this [Medium article](https://boscacci.medium.com/why-and-how-to-make-a-requirements-txt-f329c685181e), by Robert Boscacci:

>We generate and share requirements.txt files to make it easier for other developers to install the correct versions of the required Python libraries (or “packages”) to run the Python code we’ve written.

1. Inside your newly cloned repo, use `touch requirements.txt` to create a `requirements.txt` file — this is where we’ll add all packages that we want to install to our virtual environment (this is helpful for reproducibility)
2. Use [nano](https://www.nano-editor.org/) to open and edit the `requirements.txt` from the Terminal by first typing `nano requirements.text` -- this will open the file. Then add the following:

```
jupyter
pandas
numpy
matplotlib
plotnine
```

3. Save your changes and quit nano by pressing `control` + `X` then `return`
4. Now add (`git add .`), commit (`git commit -m "message"`) and push (`git push`) `requirements.txt` to GitHub

# Part 4. Setup your virtual environment:

**Note 1:** This resource has been really helpful: https://www.freecodecamp.org/news/how-to-setup-virtual-environments-in-python/ and most of the following comes from here!

**Note 2:** At this point, I'm working in the VS Code Terminal, though it shouldn't matter.

1. Install the `virtualenv` library by running `pip install virtualenv` in the Terminal -- I did this in my base (default) environment. You can tell that you're in your base environment if your Terminal looks something like this: `(base) Samanthas-MacBook-Air:carpentries-python-ecology samanthacsik$`
2. In the Terminal, `cd` into the project folder (e.g. `/carpentries-python-ecology`), and run the following command: `python<version> -m venv <virtual-environment-name>` — specifically, mine looked like this: `python3 -m venv carpe`, where `carpe` is the name I'm assigning my new virtual environment. You should now see a new folder within your project folder with the name you gave your virtual environment (e.g. `carpentries-python-ecology/carpe/`)
3. Activate your environment by running `source carpe/bin/activate` (you should now see `(carpe)` at the start of your line in the Terminal)
4. Check to see which packages are installed in your venv by running `pip list` — you should see only 2 packages: `pip` and `setuptools`
5. Install packages from `requirements.txt` by running `pip install -r requirements.txt` — after, run `pip list` again and see that there are lots of new packages in `carpe`
6. [These directions](https://www.freecodecamp.org/news/how-to-setup-virtual-environments-in-python/) recommend adding your env/ folder (e.g. `carpe/`) to a `.gitignore` -- this is because it should be easily replicated in any environment using the `requirements.txt` file. Create this using the Terminal by typing `touch .gitignore`. Use nano to open `.gitignore` by typing `nano .gitignore` then add `carpe/`.
7. Save (`command` + `X` then `return`), then add (`git add .`), commit (`git commit -m "message"`), push (`git push`) the updated `.gitignore` file
7. To deactivate an environment, type `deactivate` -- once deactivated, you should see `(base)` at the start of each line in your Terminal (as opposed to `(carpe)`)