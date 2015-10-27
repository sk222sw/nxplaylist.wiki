# Tests

## Test case 1 - Create playlist

Tests uc1

## t1.1 - Correct title

### scenario

user inputs correct title

### data

"Techno"

### expected result

playlist is created

### pass/fail

pass

***

## t1.2 - Short title

### scenario

user inputs a title that is too short

### data

"90"

### expected result

playlist is not created, error message displayed

### pass/fail

pass

***

## t1.3 - Long title

### scenario

user inputs a title that is too long

### data

"012345678901234567890123456789012345678901234567890123456789"

### expected result

playlist is not created, error message displayed

### pass/fail

pass

***

## t1.3 - Invalid title

### scenario

user inputs a title that has invalid characters

### data

"++.,/( eh"

### expected result

playlist is not created, error message displayed

### pass/fail

pass

***
***

## Test case 2 - Show playlist

Tests uc2

## t2.1 - Show playlist

### scenario

user clicks a playlist "80s" and the correct playlist is loaded

### data

-

### expected result

playlist "80s" is loaded

### pass/fail

pass

***
***
