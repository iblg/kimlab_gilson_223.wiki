The installation of 32-bit Python into a micromamba environment proved rather tricky. If the Kimlab Lenovo computer's gsioc-win-32 environment ever develops problems, or similar software needs to be installed elsewhere, follow these instructions (for installing 32-bit Python onto a 64-bit Windows computer).

# 32-Bit Python Installation Instructions Using `micromamba` (Recommended)
I apparently was able to create a 32-bit Python using a micromamba environment, but I forgot how. Maybe ask an AI.

# 32-Bit Python Installation Instructions Using `venv`
1. Go to Python.org/downloads. Download a 32-bit distribution of Python 3.
2. Install the Python interpreter by navigating to the folder containing the interpreter (in my case, it was at `C:\Users\admin\Downloads\Python-3.13.5-32.exe`) and double-clicking it.
During the installation, make sure to note the location it downloads to (In my case, it was at `C:\Users\admin\AppFiles\Local\Python\Python-3.13.5-32.exe`).

Make sure as well to check the `add to PATH` box in the installer.

3. Using your terminal, navigate to the directory where you would like to locate your 32-bit python virtual environment. In my case it was `C:\Users\admin\dev\py-32`. To do this, enter `cd <path_to_directory>` to your terminal. In this case, I entered `cd C:\Users\admin\dev\py-32`. 
4. Create a virtual environment using venv (I was not able to get one to work using miniconda or micromamba). I chose to name my environment py-32-env.
Enter the following in terminal:
`"<path_to_interpreter>” venv -m <name_of_env>`

(Replace the path with the path to the Python interpreter that you noted down during installation, and `<name_of_env>` with whatever you decided to call your environment.)

5. Verify that the virtual environment was set up properly. Navigate into the folder and run
`ls -F`

to view the folder contents. It should contain a folder called Scripts which should contain activate. If it does not, something likely went wrong in the creation of the virtual environment.

6. To activate the virtual environment, run
`source Scripts/activate`

(note: this syntax is for my preferred terminal program, Git Bash. If you are using PowerShell or other terminal programs, the syntax may be different).

7. Your terminal should show the name of the virtual environment prepended, indicating that the environment is activated.
8. Run the code included in the programmer toolkit. Install any additional packages that you may need using pip.
9. When finished, run `deactivate` on your terminal to deactivate the virtual environment.