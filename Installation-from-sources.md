# Installation instructions
1. Install python >= 3.6 interpreter ([https://www.python.org/downloads/](https://www.python.org/downloads/)). For Windows, add the interpreter to PATH.  
**WARNING:** You may run into a lot of unexpected errors if you have Unicode in your path to python stuff. It may happen, as default USER_SITE is in %APPDATA%. You can check this with `python -m site`.  
To override this, set an environment variable [PYTHONUSERBASE](https://docs.python.org/3.7/using/cmdline.html#envvar-PYTHONUSERBASE)
2. Install GDAL  
`sudo add-apt-repository -y ppa:ubuntugis/ppa && sudo apt update`  
`sudo apt-get install -y libgdal-dev gdal-bin`  
Check install with `gdal-config --version`  
For Windows, download GDAL core and Python bindings from [http://www.gisinternals.com/release.php](http://www.gisinternals.com/release.php). It is critical that your Python interpreter was the same bitness (e.g. x32, x64), as GDAL.
3. Create a virtual environment  
`python3 -m pip install virtualenv --user` - if you don't have one installed already  
`python3 -m virtualenv venv`  
Launch activate script in venv/bin or venv/Scripts for you platform (for Linux `source venv/bin/activate`)
3. Install numpy first  
`pip install numpy`  
If you are going to use a wheel for the next step, you probably should get a numpy wheel from the same source
4. Then install gdal for python.  
``pip install --global-option=build_ext --global-option="-I<path to gdal libraries>" GDAL==`gdal-config --version` `` 
For Linux path to GDAL is usually `/usr/include/gdal`  
Perhaps using [a wheel](https://www.lfd.uci.edu/~gohlke/pythonlibs/#gdal) with `pip install <gdal file>.whl` is an easier option
5. After that install all the requirements   
`pip install -r requirements.txt`  
You may be required to set an environment variable GDAL_VERSION  
`export GDAL_VERSION=<gdal version>` (for Windows `set GDAL_VERSION=<gdal version>`)  
You also probably won't be able to install fiona, rasterio and other gdal-dependent stuff on Windows. To overcome that you can do a install with `--global-option="-I<path to gdal libraries>"` or use wheels ([fiona](https://www.lfd.uci.edu/~gohlke/pythonlibs/#fiona), [rasterio](https://www.lfd.uci.edu/~gohlke/pythonlibs/#rasterio), [shapely](https://www.lfd.uci.edu/~gohlke/pythonlibs/#shapely)) once again.  
The setup must be completed with code 0 in order to work.  
6. Build UI files  
Launch `scripts/buildUI.sh` (or `scripts/buildUI.bat`) 
7. Launch the app  
`cd src`  
`python main.py`

# Troubles with OpenGL
You may be required to change the version of OpenGL used in the program. This program was tested for `#version 320 es`, however, it should work fine with versions 300, 330 and core versions as well.  
Sometimes changing a videoadapter can solve some problems.