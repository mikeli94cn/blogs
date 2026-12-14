Bash (Bourne Again Shell) is the default command-line interpreter for most Linux and macOS systems. A Bash script is simply a text file containing a sequence of commands that the shell executes in order.

Every Bash script must start with a Shebang (#!/bin/bash) on the absolute first line. This tells the system exactly which interpreter to use to run the file.

------------------------------

## 🚀 Core Fundamentals & Code Demos

Here are the essential building blocks of Bash programming with ready-to-run examples.

## 1. Variables and User Input

* **Rule:** Do not use spaces around the equals sign (=) when assigning variables.
* **Rule:** Use the $ symbol to read or reference a variable.

#!/bin/bash

# Assigning a variable (No spaces around '=')

## NAME="Alice"

## Echo "Hello, $NAME!"

# Reading user input from the terminal

## Echo "What is your favorite programming language?"

## Read LANGUAGE

## Echo "Awesome, $LANGUAGE is great!"

## 2. Conditional Statements (if/else)

* **Rule:** You must put spaces inside the square brackets [] of the conditional check.
* **Rule:** Always wrap your string variables in double quotes "$VAR" to prevent bugs if the variable is empty or contains spaces.

#!/bin/bash

## Echo "Enter a number:"

## Read NUM

# -gt means "greater than". Other flags: -lt (less than), -eq (equal)if [ "$NUM" -gt 10]; then

## Echo "The number is greater than 10."elif [ "$NUM" -eq 10]; then

## Echo "The number is exactly 10."else

## Echo "The number is less than 10."fi

## 3. Loops (for and while)

Loops allow you to iterate over sequences, files, or arrays efficiently.

#!/bin/bash

Echo "--- For Loop Example ---"# Loop through a predefined list of itemsfor FRUIT in apple banana cherry; do

## Echo "I like eating ${FRUIT}s"done

## Echo "--- While Loop Example ---"# Loop until a condition is met

## COUNT=1while [ "$COUNT" -le 3]; do

## Echo "Count is: $COUNT"

## COUNT=$((COUNT + 1)) # Simple arithmetic calculation syntaxdone

## 4. Functions

Functions allow you to reuse code blocks. Arguments passed to a function are accessed using positional parameters like $1 (first argument), $2 (second argument), etc.

#!/bin/bash

# Define the function

greet_user() {

## Local USERNAME=$1 # 'local' keeps the variable inside this function

## Echo "Welcome back, $USERNAME!"

}

# Call the function and pass an argument

greet_user "Bob"

------------------------------

## 🛠️ How to Run Your Bash Script

To execute a Bash script on your system, follow these three steps in your terminal:

1. **Create the file:** Save any of the code blocks above into a file named myscript.sh.
2. **Make it executable:** Give the file run permissions by executing:

   Chmod +x myscript.sh

3. **Run the script:** Execute it from your current directory:

   ./myscript.sh

To help customize the next step, tell me:

* Are you trying to automate a specific task (like backing up files, renaming data, or monitoring a system)?
* Do you need to learn how to handle command-line arguments passed directly to the script?
