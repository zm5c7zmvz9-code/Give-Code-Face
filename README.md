# Give-Code-Face

## Project Description
Give-Code-Face is a student grade checker that calculates letter grades, pass/fail results, and average marks for three courses.

## Author
Mamie-Dolly Sillah
Cohort A
Grade Checker

# How to run main.py

The program can be run using Google Colab without installing Python locally. (This is what i did)

1. Open Google Colab.
2. Tap on “new notebook”
3. Upload or open the main.py file in a notebook.
4. Run the code.
5. Enter your marks for the three courses when prompted.
6. The program will display each course's letter grade, pass/fail status, overall result and average mark.

Note: Make sure all three marks are between 0 and 100, or else an error will be displayed.
## Link to live app
https://claude.ai/artifact/PFk2Srh1aNtiNZ1rDvrLeb
## Features
- Accepts marks for three courses.
- Checks whether marks are between 0 and 100.
- Calculates letter grades.
- Determines pass or fail for each course.
- Calculates the average mark.
- Determines the overall result.

## Grading System

| Marks | Grade |
|---|---|
| 80–100 | A |
| 70–79 | B |
| 60–69 | C |
| 50–59 | D |
| 0–49 | F |

## Passing Requirement
Students must score at least 50 in all three courses to receive an overall pass.

## Technologies Used
- Python
- HTML
- CSS
- JavaScript

## Testing
The Python program and web application were tested using five test cases to compare their outputs.

| Test | Input (Course 1, 2, 3) | Python Output | App Output | Match |
|---|---|---|---|---|
| 1 | 85, 75, 65 |Overall pass |Overall pass |Yes |
| 2 | 50, 50, 50 |Overall pass |Overall pass |Yes |
| 3 | 49, 80, 80 |Overall fail |Overall fail |Yes |
| 4 | 100, 0, 50 |Overall fail |Overall fail |Yes |
| 5 | 101, 70, 80 |Invalid marks |Invalid marks |Yes |

# Reflection
The Python code’s grading system, calculations, if/else statements, and pass/fail conditions were recognizable in the app. Both programs produced the same results across all five test cases. AI helped create a more visually appealing interface with organized results and clear pass/fail indicators. Students would benefit from using this app to check their grades. Before releasing it, I would improve its design, make the instructions clearer, and ensure it is easy for everyone to use.


