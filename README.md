# CS5944 Assignment 2

A brief description of how to execute the Python program (app.py) in your computer terminal.

## Prerequisite files

The user must have the following two files in the same directory on their computer.

- app.py: The main Python script for creating the web-based visualisation.
- highest_holywood_grossing_movies.csv: The data file referenced by the Python script.

## Execution instructions

The user must install the required libraries to run the program successfully.

### Step 1: Install required libraries

The program uses pandas, numpy, plotly, dash, and scikit-learn. These can all be installed at once using the pip command.

Open the terminal, navigate to the directory where the files are saved, and run the following command:

- pip install pandas numpy plotly dash scikit-learn

### Step 2: Run the Python program

Once the libraries are installed, they should execute the script using the python3 command (or just python if that's how their system is configured for Python 3).

- python3 app.py

### Step 3: Access the application

The program will start a web server and print the address to the terminal.

The user should see output like this:

--- Starting Dash Application ---
Dash is running on http://127.0.0.1:8050/
 * Serving Flask app '__main__'
 * Debug mode: off

They should open a web browser (like Chrome, Firefox or Edge) to navigate to the address:

http://127.0.0.1:8050/

The interactive dashboard will appear in their browser. They can stop the program in the terminal by pressing Ctrl + C.
