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
- Have to close and reopen the program to run a different radionuclide

### Possible Added Features
- Dropdown menu combined with search autocomplete for radionuclides
- A way to see your previous input history and bring those up again instead of having to recalculate
- Selecting multiple outputs to create a report
- Make the table more readable with lines
- A way to update data values being used for calculations

# 10/5/2022

- Looked into the data files
- Found the equations being used to calculate the risk
- Looked at various software options and made table of pros/cons
- TODO: Insert table below

# 10/14/2022
- Chose Tauri, React, and Typescript as tech stack
- Created initial project and pushed it to GitHub
- Tried to verify equations were correct, was not successful

# 10/19/2022
- Received the correct way to perform the calculations and what variables to plug in
- TODO: Insert excel table below
- Created first design in Figma

# 10/28/2022
- Reviewed different initial designs and chose one to iterate on going forward

# 11/4/2022
- Planned project timeline and milestones

# 12/21/2022
- **Questions:**
- Usage function data is from 1997, what is the process of updating it?
- Are the titles for the data menu tabs good?
- Go over slides for Communications meeting
