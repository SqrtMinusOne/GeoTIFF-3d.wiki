1. Install GDAL  
`sudo add-apt-repository -y ppa:ubuntugis/ppa && sudo apt update`  
`sudo apt-get install -y libgdal-dev gdal-bin`  
Check install with `gdal-config --version`  
For Windows, download GDAL core and Python bindings from (http://www.gisinternals.com/release.php)[http://www.gisinternals.com/release.php)
2. Install python >= 3.6 interpreter ([https://www.python.org/downloads/](https://www.python.org/downloads/)). If you are crazy enough to install all the stuff on Windows, add the interpreter to PATH.  
3. Create a virtual environment  
`python3 -m pip install virtualenv --user` - if you don't have one installed already  
`python3 -m virtualenv venv`  
`source venv/bin/activate` to activate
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
