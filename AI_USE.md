AI Platform Used: Claude

### Prompt 1
"Build a simple, mobile-friendly web page that does exactly
the same thing. Keep every rule, number and condition from my code the same. Don't add new features. # Grade Checker
# Collect marks from the user

print("Enter your mark for Course 1")
course1 = float(input())

print("Enter your mark for Course 2")
course2 = float(input())

print("Enter your mark for Course 3")
course3 = float(input())


# Check whether marks are within the valid range
if (course1 < 0 or course1 > 100 or
    course2 < 0 or course2 > 100 or
    course3 < 0 or course3 > 100):

    print("Invalid marks. Must be between 0 and 100")

else:

    # Course 1 grading
    if course1 >= 80:
        grade1 = "A"
    elif course1 >= 70:
        grade1 = "B"
    elif course1 >= 60:
        grade1 = "C"
    elif course1 >= 50:
        grade1 = "D"
    else:
        grade1 = "F"

    # Course 1 pass or fail
    if course1 >= 50:
        result1 = "PASS"
    else:
        result1 = "FAIL"

    # Course 2 grading
    if course2 >= 80:
        grade2 = "A"
    elif course2 >= 70:
        grade2 = "B"
    elif course2 >= 60:
        grade2 = "C"
    elif course2 >= 50:
        grade2 = "D"
    else:
        grade2 = "F"

    # Course 2 pass or fail
    if course2 >= 50:
        result2 = "PASS"
    else:
        result2 = "FAIL"

    # Course 3 grading
    if course3 >= 80:
        grade3 = "A"
    elif course3 >= 70:
        grade3 = "B"
    elif course3 >= 60:
        grade3 = "C"
    elif course3 >= 50:
        grade3 = "D"
    else:
        grade3 = "F"

    # Course 3 pass or fail
    if course3 >= 50:
        result3 = "PASS"
    else:
        result3 = "FAIL"

    # Calculate average
    average = (course1 + course2 + course3) / 3

    # Check overall result
    if course1 >= 50 and course2 >= 50 and course3 >= 50:
        print("Overall Pass")
    else:
        print("Overall Fail")

    # Display results
    print(course1, grade1, result1)
    print(course2, grade2, result2)
    print(course3, grade3, result3)

    # Display average
    print("Average:", average)"

What it changed: Converted my Python grade checker into a simple web page while keeping the original grading rules and calculations.

### Prompt 2
"Change the colour scheme to be pink."

What it changed: Changed the website's colour scheme to pink.

### Prompt 3
"Change the layout, let it look more eye-catching and professional."

What it changed: Improved the layout to make the website more visually appealing and professional.

### Prompt 4
"Change it to have a clearer error message."

What it changed: Improved the error message to make invalid marks easier for users to understand.
