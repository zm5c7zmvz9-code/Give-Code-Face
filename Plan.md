PSEUDOCODE
START

DISPLAY “Enter your mark for Course 1”
INPUT course1
DISPLAY “Enter your mark for Course 2”
INPUT course2
DISPLAY “Enter your mark for Course 3”
INPUT course3

IF course1 <0 OR course1 >100 OR
course2<0 OR course2> 100 OR
course3 <0 OR course3 >100

DISPLAY “Invalid marks. Must be between 0 and 100”

ELSE

IF course1 >= 80 THEN
    grade1 = "A"
ELSE IF course1 >= 70 THEN
    grade1 = "B"
ELSE IF course1 >= 60 THEN
    grade1 = "C"
ELSE IF course1 >= 50 THEN
    grade1 = "D"
ELSE
    grade1 = "F"
ENDIF

IF course1 >= 50 THEN
    result1 = "PASS"
ELSE
    result1 = "FAIL"
ENDIF

IF course2 >= 80 THEN
    grade2 = "A"
ELSE IF course2 >= 70 THEN
    grade2 = "B"
ELSE IF course2 >= 60 THEN
    grade2 = "C"
ELSE IF course2 >= 50 THEN
    grade2 = "D"
ELSE
    grade2 = "F"
ENDIF

IF course2 >= 50 THEN
    result2 = "PASS"
ELSE
    result2 = "FAIL"
ENDIF

IF course3 >= 80 THEN
    grade3 = "A"
ELSE IF course3 >= 70 THEN
    grade3 = "B"
ELSE IF course3 >= 60 THEN
    grade3 = "C"
ELSE IF course3 >= 50 THEN
    grade3 = "D"
ELSE
    grade3 = "F"
ENDIF

IF course3 >= 50 THEN
    result3 = "PASS"
ELSE
    result3 = "FAIL"
ENDIF

DISPLAY course1, grade1, result1
DISPLAY course2, grade2, result2
DISPLAY course3, grade3, result3

average = (course1 + course2 + course3) / 3

DISPLAY average

IF course1 >= 50 AND course2 >= 50 AND course3 >= 50 THEN
    DISPLAY "OVERALL PASS"
ELSE
    DISPLAY "OVERALL FAIL"

ENDIF



END
