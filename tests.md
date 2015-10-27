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

## Test case 3 - Delete playlist

Tests uc3

## t3.1 - Delete playlist

### scenario

user presses _Delete playlist_ in the "Techno" playlist and the correct playlist is deleted

### data

-

### expected result

playlist is deleted

### pass/fail

pass

***
***

## Test case 4 - Create playlist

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
***

## Test case 4 - Create track

Tests uc4

Note: URL validation has not yet been implemented and is therefore not tested yet, although it's part of uc4.

## t1.1 - Correct title

### scenario

user inputs correct title

### data

title: "Fôret De Vin - Lifeline"
url: "https://www.youtube.com/watch?v=hsuK8Th8Ymk"

### expected result

track is added to playlist

### pass/fail

pass

***

## t4.2 - Short title

### scenario

user inputs a title that is too short

### data

title: "mu"
url: "https://www.youtube.com/watch?v=hsuK8Th8Ymk"

### expected result

track is not created, error message displayed

### pass/fail

pass

***

## t4.3 - Long title

### scenario

user inputs a title that is too long

### data

title: "WOW THIS SONG IS SO GOOD I CANNOT STOP LISTENING TO IT"
url: "https://www.youtube.com/watch?v=hsuK8Th8Ymk"

### expected result

track is not created, error message displayed

### pass/fail

pass

***

## t4.4 - Invalid title

### scenario

user inputs a title that has invalid characters

### data

"++.,/( eh"

### expected result

track is not created, error message displayed

### pass/fail

pass

## Test case 5 - Delete track

Tests uc5

## t5.1 - Delete playlist

### scenario

user presses _Delete track_ in the "80s" playlist and the correct track is deleted

### data

-

### expected result

track is deleted

### pass/fail

pass

***
***