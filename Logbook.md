# Logbook

## Week 1

###### 19-10-2020 - Tech Track Kickoff

- Created Github Repository
- Created Wiki for the Repository
- Working on importing the data from the survey
- Taking a quick look at the RDW dataset

###### 20-10-2020 - Functional Programming

- Further setting up of the Github repo
- Working on cleaning up the survey data
- Taking a further look at the RDW dataset

###### 21-10-2020 - Practice day, cleaning up

- Live coding with Laurens about functional programming
- Refactoring code with insights from the lecture

###### 22-10-2020 - Looking for insights

- Further refactoring of code

  - Relearning about Map, Filter and Reduce. I already worked with these JavaScript operators before but never fully understood them. I feel like I have a way better understanding now how the function works you pass into them. Still black magic but a bit less. See some more of my insights [here](https://github.com/Vuurvos1/frontend-data/wiki/SurveyData#from-for-to-map) how you can turn for loops into _Map_

- Cleaning the survey dataset
- Learning more about functional programming
- Learning about Regex, Map, Filter and Reduce

###### 23-10-2020 - Coaching session

- Updating my wiki with a debrief, information about Functional Programming and cleaning data
- Talking with Danny about coding and motivation for the project and how to get myself more motivated for the project. We also unanimously decided that Microsoft Teams isn't a great application.

## Week 2

###### 26-10-2020 - Group Brainstorm

- Splitting up my code into modules
- Making my code more 'functional'
- Importing data from the RDW API in node.js

###### 27-10-2020 - Async, Await

- Live coding with Laurens about async, await and promises
- Restructuring some of my repo

###### 28-10-2020 - Giving feedback

- Lecture Robert about JavaScript export and modules
- Learning about GeoJSON and Centroids
  - Maybe I should have to spend a bit less time into looking into Centroids since there are NPM packages that handle this math for you. I sometimes get way too excited about these not too important math problems
- Brainstorming more Research questions
- Gave feedback to other students in the support group about there Research questions

###### 29-10-2020 - Guest lecture Serena Volkskrant

- Lecture from Serena about data visualisations at the Volkskrant
- Peer feedback
- Updating the wiki and readme

###### 30-10-2020 - Starting with D3

- Lecture from Laurens about D3.js
- Updating the wiki
- Small bit of coding

## Week 3

###### 2-11-2020 - Frontend Data Intro

- Introduction to Frontend Data
- Created a new repo for Frontend data
- D3 gotchas lecture from Danny
- Working a bit on my concept
- Started coding with D3

###### 3-11-2020 - Combining Data

- More learning about D3
- Lecture Rijk about combining datasets
- Refactored my data combine function

###### 4-11-2020 - No more Vizhub

- Setting up D3 in my frontend-data repo
- Setting up Parcel
- Lecture Laurens D3

###### 5-11-2020 - Meeting Volkskrant

- Feedback from the Volkskrant about my concept
  - Overall I was on the right track, I just needed to make sure I would normalize my data based on the population density to ensure a propper visualization

###### 6-11-2020 -

- Talk with Laurens about d3 problems
- Watching some basic d3 tutorials
- Plotting garages on my map
- Trying to get my hexagons coloured

## Week 4

###### 9-11-2020 - Hexagons breakthrough

- A bit of code cleaning
- Fixed hexagons (apparently it was a datatype issue where the source data needed a lat and lng)
  After a long time of trying and checking more examples from the _d3.hexgrid_ library
- Hosting my site on Glitch. For my project I also wanted a backend to do most of the data combining and crunching to alleviate some stress from the client. This data formatting could then also be cashed to save on even more performance.
  Overall quite happy with how Glitch works except that starting up the project and building it can be quite slow, things that went way faster on Heroku for example

###### 10-11-2020 - Bars

- Updating wiki
- Updating repo and taking code standards to a new level (or just refactoring some code)
- Found a small? maybe a major issue with the _d3.hexgrid_ library I am using.
  - When creating my map using d3 each hexagon so I created a [function to append the data from my dataset back into the hexgrid](https://github.com/Vuurvos1/frontend-data/blob/6a5dbf7415dacec184b0038e7cb5dc868497169b/public/js/modules/chartHelpers.js#L28-L47) although this seems inefficient to me because you have to loop over 2000+ elements and for each of these elements perform a search in another 2000+ elements. I think the only real way to fix this problem is to change the source code of the _d3.hexgrid_ library to append the data from the dataset to each hexagon in the first place.

###### 11-11-2020 - D3 Update loop

- Getting a better understanding of the D3 update loop by implementing it
- read about my findings [here](https://github.com/Vuurvos1/frontend-data/wiki/D3Vizualizing#d3-update-loop)
- Mad coding and documenting

###### 12-11-2020 - Last sprint

- Mad coding
- Peer reviewing Ralfs repo
- Implementing feedback from [Ralfs Issue](https://github.com/Vuurvos1/frontend-data/issues/1)
- General cleaning of the repo
- Filling the wiki with more information
- Moving files from the functional programming Wiki

###### 13-11-2020 - Death

- Review with teacher number 2 👀
