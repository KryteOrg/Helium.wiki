# Getting ready

1. Go to **Releases**, and pick the version you want to **Build** or **Run**  
2. Download **Source Code**  
3. Extract it  
4. Open up your Terminal  
5. Navigate to the extracted folder (Helium-master)  

***

# Running

In your Terminal, run `python3 browser/` (for *nix), for Windows run `python browser/`  

***

# Compiling

>[!TIP]
> Please for the love of god do this in a python environment.  
> Unless you are happy with the executable being 2GB.

Install PyInstaller via pip `pip install PyInstaller`  

Convert logo.png to logo.ico and put it in the directory you extracted

## For *nix

In your Terminal, run `python3 -m PyInstaller -n Helium -i icon.ico browser/__main__.py --clean --strip`

## For Windows

Its basically the same, but we rename \_\_main\_\_.py to \_\_main\_\_.pyw (both in terminal, and in the browser/ directory)