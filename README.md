# Wygen

## Description:    

  A simple program to generate wiegand card numbers in binary for input to another project of mine [Reader_Imitator](https://github.com/surferjreb/Reader_Imitator).  This generates a text file with the binary card numbers that can be saved to a RPI Pico or Pico 2 to send card numbers to a access control system door controller or input.  This is written to only generate Wiegand 26 bit cards.  This could be adjust to create different bit lengths for wiegand input...    

> This was developed using TDD, at least the card generation part of the program, not so much for the GUI.  When you start the app you will be greeted by a utility interface.  There you will specify your card number range and facility code.  As long as the values are within the Wiegand 26 bit format ranges.  It will create a text file of the binary card numbers.  This will be created in the same folder the app is excuted from.    

### Wiegand fomat Card ranges    

> Facility code range = 0 - 256    
> Card number range = 0 - 65,535    


## Dependencies:
> 1. tkinter GUI toolkit

## Issues:    

> 1. File is not saved directly to pico.    
> 2. Structure of program.    

> [!NOTE]
>    *Working on refactoring gui structure and execution.*    

## Plans:    

> 1. Refactoring GUI.  
> 2. Adding ability to create other card formats. i.e. - 32, 37 bit card formats.    

## Version:    

> 1.0.0

## Instructions    

> [!NOTE]
> This has only been tested on Ubuntu, Fedora...  Might try it out on a Windows box...

1. Download the code or clone the project.
2. Change directory to the project folder.
3. Create a virtual env `python -m venv .venv`.
4. Activate the vitual env depending on your OS.  For example on a linux OS `. .venv/bin/activate`
5. Install dependencies `python3 -m pip install -r requirements.txt`.    

> [!NOTE]
> This is actually empty, you can skip this...  I would take this time to install tkinter.
> Its a python module used for displaying the gui..  In most cases if you have never ran a
> python program that has used it, you probably need to install it.  
> For Ubuntu: `sudo apt install python3-tk` for Fedora: `sudo dnf install python3-tkinter`

5. As the above note states, now would be a good time to install the python tkinker tool kit for your OS.
6. run `python3 wygen.py`.
7. generate some cards.
8. You should find a `cards.txt` file in the folder you executed the program from.