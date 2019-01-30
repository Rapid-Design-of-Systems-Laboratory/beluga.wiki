Setting up the Python development environment with Anaconda
-----------------------------------------------------------

1. Install Anaconda Python 3.5+ (https://www.anaconda.com/distribution/). This guide assumes Python 3.7.

2. Get the latest copy of `beluga`

```
    $ git clone https://github.com/Rapid-Design-of-Systems-Laboratory/beluga
```

3. Set up a new Python 3.7 virtual environment with

```
    $ conda create -n beluga-dev-py37 python=3.7
```

4. a. On Linux and Mac OS machines, activate the virtual environment with

```
    $ source activate beluga-dev-py37
```

4. b. Windows machines do not need to be sourced

```
    $ activate beluga-dev-py37
```

5. Run the following commands in command line in the folder where you cloned the code

```
    $ conda update conda
    $ conda update --all
    $ pip install -e .
```

Note that Anaconda is not required, so installation into development mode will be different on other environment managers.

Coding new features
-------------------

1. Start a new issue: (!) Issues on GitHub

    a. `git pull` Make sure you have the latest copy of **master**.
    
    b. `git checkout -b I# master` Create the **I#** branch locally based upon the **master** branch.
    
    c. `git push -u origin I#` Create the branch on the server.
    
2. Write code and push commits:

    a. Each commit message should begin with `Ref ##` to reference the issue number (i.e. `Ref #1` to reference issue #1)

    b. `git push` Push latest commits to the server.
    
3. End a task: (from **master**)

    a. `git checkout master` Set **master** as the working branch locally.
    
    b. `git branch -D I#` Delete **I#** locally. You no longer need it because everything is pushed to the server.
    
    c. `git merge --no-ff origin/I#` Merge the task into **master** and preserving branch history. All changes in **master** will show up as a single commit keeping the log simpler. The complete commit history will be preserved in **I#**.
    
    d. `git push` Push any changes to **master** to the server.
    
    e. `git push origin :I#` Delete **I#** from the server. It will still remain in the history along with every individual commit to it that was pushed, but it won't be cluttering up the workspace.

Running unit tests
------------------

It is essential to ensure all changes do not break existing features. To run unit tests, do

```
    $ python -m pytest
```

in the root directory. Some examples take quite some time to run. Run a faster version by

```
    $ python -m pytest beluga/
```

or running the `run_tests_lite.sh` shell script.