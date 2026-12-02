# Wygen

> ## Description:  
> ###  **A simple program to generate wiegand card numbers in binary for input to another project of mine [Reader_Imitator](https://github.com/surferjreb/Reader_Imitator).  This generates a text file with the binary card numbers that can be saved to a RPI Pico or Pico 2 to send card numbers to a access control system door controller or input.  This is written to only generate Wiegand 26 bit cards.  This could be adjust to create different bit lengths for Wiegand input...**

> This was developed using TDD.  When you start the app you will be greeted by a utility interface.  There you will specify your card number range and facility code.  As long as the values are within the Wiegand 26 bit format.  It will create a text file of the binary card numbers.    

> Facility code range = 0 - 256    
> Card number range = 0 - 65,535    


> ## Dependencies:
> 1. pytest v6.2.5    

> ## Issues:
> 1. File is not saved directly to pico.    
> 2. Structure of program.    
> [!NOTE]
>    *Working on refactoring gui structure and execution.*

> ## Plans:
> 1. Refactoring GUI.
> 2. Adding ability to create other card formats. i.e. - 32, 37 bit card formats.

> ## Version:
> 1.0.0
