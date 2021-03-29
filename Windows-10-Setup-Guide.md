## Setup
* Install python version 3.8 or current.  
* Create virtual environment and install dependencies.  
  You can use powershell on windows 10 or cmd shell on windows 7.  
  * Create sf_nnue_trainer folder or any folder name on your drive c or any drive, we will put mabigat in this folder.
    * mkdir sf_nnue_trainer
    * Create venv virtual environment folder under sf_nnue_trainer
      * cd sf_nnue_trainer 
      * python -m venv venv
      * activate this environment
        * ./venv/scripts/activate
      * Install optuna.  
        * pip install optuna
      * Intall pandas.   
        * pip install pandas
      * Install optuna dashboard to see the optimization in the browser live.  
        * pip install optuna-dashboard  
      * Install the following for other visualization like val and train loss, contour plot and others.
        * pip install plotly
        * pip install sklearn
      * Download this repository
        * windows 10
          * git clone https://github.com/fsmosca/Mabigat.git
          * Once done we can cd to Mabigat folder
            * cd Mabigat
          * You can now use mabigat.py  
            * python mabigat.py --help or  
            * python mabigat.py --ini-file ./ini/example.ini
          
        * windows 7  
          Download `https://github.com/fsmosca/Mabigat/archive/refs/heads/main.zip` and unzip  
          * cd Mabigat-main
          * You can now use mabigat.py  
            * python mabigat.py --help or  
            * python mabigat.py --ini-file ./ini/example.ini

### Console log
```
PS F:\> mkdir sf_nnue_trainer
PS F:\> cd sf_nnue_trainer
PS F:\sf_nnue_trainer> python --version
Python 3.9.1
PS F:\sf_nnue_trainer> python -m venv venv
PS F:\sf_nnue_trainer> ./venv/scripts/activate
(venv) PS F:\sf_nnue_trainer> pip install optuna
(venv) PS F:\sf_nnue_trainer> pip install pandas
(venv) PS F:\sf_nnue_trainer> pip install optuna-dashboard
(venv) PS F:\sf_nnue_trainer> pip install plotly
(venv) PS F:\sf_nnue_trainer> pip install sklearn
(venv) PS F:\sf_nnue_trainer> git clone https://github.com/fsmosca/Mabigat.git
(venv) PS F:\sf_nnue_trainer> dir


    Directory: F:\sf_nnue_trainer


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        29/03/2021  11:48 am                Mabigat
d-----        29/03/2021  11:42 am                venv


(venv) PS F:\sf_nnue_trainer> cd Mabigat
(venv) PS F:\sf_nnue_trainer\Mabigat> dir


    Directory: F:\sf_nnue_trainer\Mabigat


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        29/03/2021  11:48 am                book
d-----        29/03/2021  11:48 am                cutechess
d-----        29/03/2021  11:48 am                docs
d-----        29/03/2021  11:48 am                engine
d-----        29/03/2021  11:48 am                ini
-a----        29/03/2021  11:48 am           2040 .gitignore
-a----        29/03/2021  11:48 am          35823 LICENSE
-a----        29/03/2021  11:48 am          45051 mabigat.py
-a----        29/03/2021  11:48 am           2049 match.py
-a----        29/03/2021  11:48 am          35452 README.md


(venv) PS F:\sf_nnue_trainer\Mabigat> python mabigat.py --help
usage: mabigat v0.1.0 [-h] --ini-file INI_FILE

Mabigat NNUE net hyperparameter optimizer

optional arguments:
  -h, --help           show this help message and exit
  --ini-file INI_FILE  The path/file or file of initialization file. Example:
                       python mabigat.py --ini-file ./ini/example.ini

mabigat v0.1.0
(venv) PS F:\sf_nnue_trainer\Mabigat>
```