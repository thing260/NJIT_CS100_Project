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

schedule_data.txt - regular test (regular)

schedule_data2.txt - testing what would happen when their is two many dynamic tasks (invalid)

schedule_data3.txt- overlapping static tasks (invalid)

schedule_data4.txt - invalid format causing file to be overwritten (a user can enter this even without touching the file) (invalid_

schedule_data5.txt - junk data in proper format (invalid)

schedule_data6.txt - 500 tiny dynamic tasks (weird)

schedule_data7.txt - negative data (invalid)

loadFile() reads schedule_data.txt be default, just rename the file names to schedule_data.txt if you want them tested.


AI USE STATEMENT:
AI was used for understanding libraries and concepts, some portions of code that were especially tricky, and understanding code and enhancing code that was written. Most of the program was already planned out before AI was used in such a way (execept the understanding the libraries), so it did not hurt out problem solving too much except when we needed to know exactly what are code did.




