# Lab 1: Grade Generator Calculator

This project consists of two parts: a Python application (`grade-generator.py`) for calculating a student's final grade and exporting the data, and a Bash shell script (`organizer.sh`) for archiving the resulting data files.

## Project Overview

The primary goal of this lab is to demonstrate proficiency in:
1.  **Python:** Interactive input, validation, conditional logic, complex calculations, and file I/O (CSV).
2.  **Bash Scripting:** Directory management, file searching, timestamp generation, file renaming, and logging.

---

## Part 1: Python Grade Generator (`grade-generator.py`)

This interactive script collects assignment details, calculates a weighted final grade, determines Pass/Fail status, and prints a summary to the console before exporting the data.

### ⚙️ Functionality

| Feature | Description |
| :--- | :--- |
| **Interactive Input** | [cite_start]The script repeatedly prompts the user for the Assignment Name, Category (FA/SA), Grade Obtained (0-100), and Weight until the user chooses to stop[cite: 31, 37]. |
| **Input Validation** | [cite_start]Ensures Grade is between 0 and 100, Category is 'FA' or 'SA' (stored as uppercase), and Weight is a positive number[cite: 39, 43]. |
| **Calculation Logic** | [cite_start]Calculates the **Weighted Grade** for each assignment: (Grade / 100) * Weight[cite: 49]. [cite_start]It sums these to find the **Total Formative** and **Total Summative** scores[cite: 52]. |
| **Final Metrics** | [cite_start]Calculates the **Total Grade** (Total Formative + Total Summative) and **GPA** (Total Grade / 100) * 5.0[cite: 53, 54]. |
| **Pass/Fail Logic** | [cite_start]A student **passes** only if they score at or above 50% in *both* the total Formative and total Summative categories (based on category weights)[cite: 55, 56]. |
| **Console Output** | [cite_start]Prints a clear summary of all calculated totals, GPA, and the final Status to the console[cite: 58]. |
| **CSV Export** | [cite_start]Creates a file named `grades.csv` with the header `Assignment, Category, Grade, Weight`, containing all user-entered data[cite: 71, 73]. |

### 🚀 How to Run

1.  Ensure you have Python installed.
2.  Execute the script from your terminal:
    ```bash
    python3 grade-generator.py
    ```
3.  Follow the on-screen prompts to enter your assignment details.

---

## Part 2: Shell Script Organizer (`organizer.sh`)

This script acts as a data organizer and archival system for any generated CSV files in the current directory.

### ⚙️ Functionality

| Step | Description |
| :--- | :--- |
| **Setup** | [cite_start]Checks for and creates an `archive` directory if it does not already exist[cite: 87]. |
| **File Processing** | [cite_start]Finds all files in the current directory ending with the `.csv` extension[cite: 88]. |
| **Renaming** | [cite_start]For each CSV file found, it generates a unique **timestamp** and inserts it into the filename[cite: 92, 94]. (e.g., `grades.csv` becomes `grades-YYYYMMDD-HHMMSS.csv`). |
| **Logging** | [cite_start]Appends a detailed log of the archival action, including the file's **entire content**, to a file named `organizer.log`[cite: 95]. [cite_start]The log accumulates entries from every script run[cite: 96]. |
| **Archiving** | [cite_start]Moves the original file to the designated `archive` directory with its new, timestamped name[cite: 97]. |

### 🚀 How to Run

1.  Ensure the script has execution permissions:
    ```bash
    chmod +x organizer.sh
    ```
2.  Run the script from your terminal (preferably after running the Python script):
    ```bash
    ./organizer.sh
    ```
3.  Check the `archive/` directory and the `organizer.log` file to view the results.

---

## 📦 Submission Requirements

The following files must be included in your final submission repository:
* `grade-generator.py`
* `organizer.sh`
* `README.md`