# App.py

1. search: Runs a search given company name
2. run_search : loops through names in data.csv and calls `search(company)` on each

# Api.py

1. functionalPosition : Runs the api call to search linkedIn for a particular company and keywords(positions). Ensures that no duplicate searches are run. Returns list of people who pass the threshold score.

2. verifyPerson : Runs the api call to pull profile data from linkedIn based on id. Calculates score for person after checking that they work at the right company. Returns list of multiple entries of one person with their different past companies. 

3. verifyExp : Called by verifyPerson to ensure the person works at the right company. Also records person's past experience. 

4. formatPerson: Formats the person dictionary and return a list of dictionaries for each person. 

# Functions.py

1. check_api_count : If the api_count has reached the max (set to 30), it will pause the program for a hour

2. getList : converts the skills dictionary to a list

3. relevanceSkills : adds the skills score if the person has 2 or more required skills

4. relevanceTitle : adds points to the score respective to the titles in scores.json

5. linkPerson : Formats person's id to the linkedIn URL

6. foundPerson : Checks if a person is above the required threshold as specified in scores.json