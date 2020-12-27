Welcome to "How to set up **Pirate-Game-Online** for Dummies"
**### How To Set Up Locally ###**

***

1. Install Python with the following link, make sure you check INSTALL TO PATH when prompted on the installer. https://www.python.org/ftp/python/3.9.1/python-3.9.1-amd64.exe
(other links for different systems...) https://www.python.org/downloads/release/python-391/

***

2. Clone the repo locally (Whatever method you want, GitHub Desktop is nice and easy)

***

3. Create a new virtual environment (pirate-game-online) with the following command by running it in the cloned repo folder
`python -m venv environment`
If this doesn't work because it can't find Python, try typing Python into the PowerShell terminal and installing it that way, then try this step again.
If it says error, permission denied accessing Python, then try reopening VS Code as Administrator and repeat this step.

***

4. Activate this environment with
`.\environment\Scripts\activate.bat`. If you have problems with this, run `Set-ExecutionPolicy RemoteSigned` in PowerShell as Administrator.

***

5. If you are using VS Code, which you probably are, you can select the python environment within VSCode itself.
There is a selector on the bottom right hand side, where you can select Python and then you should be able to select the python environment you just created with the python environment selector on the bottom left.

***

6. Install Dependencies with
`pip install -r requirements.txt`

***

7. Run the Flask app with `python app.py` #WORK IN PROGRESS, THIS MAY NOT WORK DUE TO RESTRUCTURING.

***

8. Have fun!

***
 
Written by Thomas Wood (@ThomasAWood) and Jamie Edwards (@portaljumper007)
