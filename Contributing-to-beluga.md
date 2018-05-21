Setting up the Python development environment
---------------------------------------------

1. Install [anaconda](https://www.continuum.io/downloads/) with Python 3.x

2. Get the latest copy of `beluga`

```
    $ git clone https://github.com/Rapid-Design-of-Systems-Laboratory/beluga
```

3. Set up a new Python virtual environment with

```
    $ conda create -n beluga-dev-py36 python=3.6
```

4. Activate the virtual environment with

```
    $ source activate beluga-dev-py36
```

5. Run the following commands in command line in the folder where you cloned the code

```
    $ conda update conda
    $ conda update --all
    $ python install -e .
```