# NJIT_CS100_Project

WHAT THE PROGRAM DOES: The program takes in a schedule_data.txt file (or makes one), and inputs from a user using ui, and turns it into a schedule that can be viewed as long as given data is valid

HOW TO RUN IT: just run main.py through an interpreter, it must have calculate.py in the same directory as main.py, or it will not run, schedule_data.txt will be made if it is not already their. Additionally the module tkinter was added, if your version of python does not have it, the program will not work.

MAIN FEATURES:
  take in a schedule_data.txt file
  Automatic make a schedule based on given variables
  add tasks via UI

WHO DID WHAT: 
Matt - ALL UI elements and making sure tasks were rendered.
Adam - Calculate function which validified data and turned it into a list of tasks to be rendered.
Thanh - Load and Save functions which put data into variables (or overwrote the file if it was invalid)

TESTCASES:

schedule_data - regular test

schedule_data2 - testing what would happen when their is two many dynamic tasks

schedule_data3 - overlapping static tasks

schedule_data4 - invalid format causing file to be overwritten (a user can enter this even without touching the file)

schedule_data5 - junk data in proper format

schedule_data6 - 500 tiny dynamic tasks


AI USE STATEMENT:





