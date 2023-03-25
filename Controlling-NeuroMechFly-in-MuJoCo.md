## 1. Installation
You can work on the project locally on your computer. Alternatively, you can also do it on [Google Colab](https://colab.research.google.com/). You can find instructions for both options below.

### 1.1. Developing locally
First, make Python 3.8 environment. With [Conda](https://www.anaconda.com/), you can run the following in the terminal if you are using Linux or Mac, or in the Anaconda Prompt if you are using windows.
```
conda create -n cobar python=3.8    # this creates the virtual environment
conda activate cobar    # this activates the environment. Always run it first before using flygym.
```
This can also be done with virtualenv if you are already using it for package management.

Then, download the `cobar` branch of our `flygym` package from Github (more on that later). You can simply download [this zip file](https://github.com/NeLy-EPFL/flygym/zipball/cobar/) and decompress it. Alternatively, if you're familiar with Git, you can run the following commands:
```
git clone git@github.com:NeLy-EPFL/flygym.git
cd flygym
git fetch --all
git checkout origin/mujoco
git switch -c mujoco
```

Once you have obtained the right branch of the `flygym` package, run the following inside the `flygym` folder (after activating your virtual environment) to install: `pip install -e ."[mujoco]"`

Finally, test your installation by running `python tests/test_mujoco.py`.

### 1.2. Google Colab
TODO