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

Install PyInstaller via pip `pip install nuitka`  

## For *nix

In your Terminal, run `nuitka --standalone --onefile --linux-onefile-icon=logo.png --output-filename=Helium --nofollow-imports --enable-plugins=pyside6 browser/__main__.py`

## For Windows

Rename `__main__.py` to `__main__.pyw`

In your Terminal, run `python3 -m PyInstaller -n Helium browser/__main__.pyw --strip`  

OR if you want an icon  

In your Terminal, run `python3 -m PyInstaller -n Helium -i <path to icon>.ico browser/__main__.pyw --strip`