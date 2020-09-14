# 1. Navigate to the App

In Terminal, use `cd Documents\HealthyVentures\Code` to go to where the files are stored. This is my path, but use cd to navigate to where teh code is saved that way. 

***
# 2. Setting up the Run - Edit before run

### _Be careful as you edit these files to ensure the structure is maintained_

## 1) auth.json
 * In auth.json you will need to add the linkedin account the search will be conducted on. 
 * Be very careful about making sure one account isn't conducting a lot searches, as Linkedin might block it. 
 * I'd advise rotating accounts every week or so just to be super cautious. 
 * The app will print out the number of API calls it made to Linkedin and I'd recommend not going over a 50 in a hour. 

## 2) scores.json
In scores.json you can change the scoring system. The scores associated with a particular position are added to the score from the skills.
 #### 1. List of Positions
  * This is the list of positions the app will search for.
  * Be as precise as you can. If you want 'Vice President of Product' type that but also enter 'vp of product', or other titles that the position could be called. This will ensure the most accurate results. 
 #### 2. Scores for position keywords
  * The app only searches for the above positions, but since there isn't too much control over the people Linkedin returns, the app goes through the title and identifies these keywords and gives them a score. 
 * I've added an example of this in the file right now for VP of Product.  
 #### 3. Skills_score 
  * This is the score for relevant skills (currently configured for health). 
  * If a person has two or more of the skills, they get assigned this score. 
  * You can edit the list of required skills in skills.json
 #### 4. Threshold
  *  This is the base score a person must have to be relevant.

## 3) data.csv
* This the file you will edit if you want to search for many companies. The app will loop over this list of companies. 
* Add the names of companies as accurately as you can. 
 

***
# 3. Run the App

`Python3 app.py`

Once you start the app you will have two options.

### 1. Search for a particular company

1.  Enter the company name as accurately as you can.
2.  The app will print out the number of API calls it made to LinkedIn. I'd recommend not making more than 30 per hour.
3.  The app will keep track of API calls and will automatically pause for a hour when it reaches 30 calls, but only in one search. If you rerun the app, it loses this information. 

### 2. Search Data
1. This will look at data.csv 
2. The app will keep track of API calls and will automatically pause for a hour when it reaches 30 calls. It will resume automatically. 
3. Potential problems -
   1. The computer will need to be on (not in sleep) the whole time
   2. Since the app is running in the background, it _might_ make the computer a little slow (not likely) 
4. To avoid those problems, I'd recommend not searching for more than 5-10 companies and positions at one time, and waiting for a few hours or a day between big searches. 


### Lastly, in case of very big searches such as 'google' and 'product', I'd recommend only doing one search a day. A search for all product people at Google is going to yield many result and the app will need to verify each person resulting in a lot of calls. 


# 3. Stop App mid run

Cntrl + c together in case you run into a big search that isn't ending soon.