1. Install python >= 3.6 interpreter ([https://www.python.org/downloads/](https://www.python.org/downloads/)). For Windows, add the interpreter to PATH.  
**WARNING:** You may run into a lot of unexpected errors if you have Unicode in your path to python stuff. It may happen, as default USER_SITE is in %APPDATA%. You can check this with `python -m site`.  
To override this, set an environment variable [PYTHONUSERBASE](https://docs.python.org/3.7/using/cmdline.html#envvar-PYTHONUSERBASE)
2. Install GDAL  
`sudo add-apt-repository -y ppa:ubuntugis/ppa && sudo apt update`  
`sudo apt-get install -y libgdal-dev gdal-bin`  
Check install with `gdal-config --version`  
For Windows, download GDAL core and Python bindings from [http://www.gisinternals.com/release.php](http://www.gisinternals.com/release.php)
3. Create a virtual environment  
`python3 -m pip install virtualenv --user` - if you don't have one installed already  
`python3 -m virtualenv venv`  
Launch activate script in venv/bin or venv/Scripts for you platform (for Linux `source venv/bin/activate`)
3. Install numpy first  
`pip install numpy`  
4. Then install gdal for python  
``pip install --global-option=build_ext --global-option="-I/usr/include/gdal" GDAL==`gdal-config --version` ``
5. After that install requirements   
`pip install -r requirements.txt`  
6. Build UI files  
Launch `scripts/buildUI.sh`  
7. Launch the app  
`cd src`  
`python main.py`
