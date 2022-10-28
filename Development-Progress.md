# 9/28/2022

- Identified issues to fix in version 2.2.1
- Brainstormed possible features to add to the new version

### Bugs

#### Intake
- Typing 'h' and hitting enter does not move to the next prompt
- Typing more than one character does not clear the extra characters
- The requirement to type 'h' or 'g' for inhalation and ingestion respectively could be clearer

#### Age Range
- Entering a large invalid age (ex. 1000, 0) crashes the program
- Entering a reverse age is allowed (ex. 25, 0)
- Entering the same age does not calculate exposure for less than a year
- Entering letters for ages is allowed, input validation is needed

#### Data Output
- The average male and female intake is not correct
- The risk calculated for females is incorrect

#### General
- Formatting is not consistent between prompts
- Can hit enter to exit at some stages but not others