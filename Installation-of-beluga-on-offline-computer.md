Installation of beluga on offline computer
-------------------

1. On source computer connected to internet:

    a. Create transfer folder and navigate to it

    b. Download the latest copy of `beluga`:

    ```
    $ git clone https://github.com/Rapid-Design-of-Systems-Laboratory/beluga
    ```

    c. Create folder for packages and download requirements for beluga:

    ``` 
    $ mkdir packages
    $ cd packages
    $ pip download -r ../beluga/requirements.txt
    ```

    Note: If source computer differs in platform or Python version, use `$pip download -r ../beluga/requirements.txt --platform <win32/linux_x86_64/macosx-10_10_x86_64/etc.> --python-version <35/36/37>`

    d. Compress transfer folder and transfer to recipient computer

2. On recipient computer 

    a. Unzip transfer folder to destination and rename if desired

    b. If desired, setup virtual environment in folder:
    ```
    $ python -m venv .
    ```
    Activate virtual environment on Windows:
    ```
    $ Scripts/activate.bat
    ```
    Activate virtual environment on Linux/macOS:
    ```
    $ source bin/activate.bat
    ```

    c. Navigate into beluga folder and run:
    ```
    $ pip install -e . --no-index --find-links ..\packages\
    ```