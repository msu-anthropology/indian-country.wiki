You now know how to use GitHub and write web pages using HTML. There are just two more pieces of information you will need for this project: how to perform a pull request, and how to turn in your location data.  

# Perform a Pull Request
Pull requests are how software developers “turn in their work”. It merges the code from one repository with another. This semester you will perform at least two pull requests (but probably more): once by the end of this week to turn in the work you’ve done so far; and then a second time to turn in your final project to the original Indian Country Repository.
1. The owner of the repository (partner A) will have to  create the new pull request 
    1. In your forked repo on github.com, click New pull request. Should be:
        * Base fork: msu anthro/indian-country-ss20  base: master <- head fork: student/indian-country-ss20  compare: master
          * Reverse the order to pull changes onto your repository
    2. Click Create pull request
        * Can edit/add a summary and description if you want. 
          * [ Troubleshoot: if you committed to master in desktop client twice then you might have to summarize/describe both commits]
    3. Click Create pull request again
    4. A yellow box appears while it’s creating the request which then turns  green if the branch/request has no conflicts
        * [Troubleshoot: If there are conflicts, don’t worry – work is still turned in and I can go in and try to locate the issues]
2. The LEADR GA will approve the pull request and merge the repositories 

# Using the Indian Country Google Form to turn in location data (will discuss next class)
1. You will be invited to add information for your project using a Google Form.
2. Find the location associated with your project on Google maps
    1. Hold Shift and click on the spot where your site is
    2. A gray pin will appear on the map and coordinates at the bottom of the page 
        * click on those coordinates
    3. A sidebar pops up where you can easily copy and paste the latitude (1st set of numbers) and longitude (2nd set of numbers)
    4. Fill out the location in the google form
3. Follow the directions on the google form to fill out info for the rest of the pop-up 
    * `<h3>project-name</h3>` - the name of your project
    * `<h4>community</h4>` - the community associated with your project
    * **introduction** - An introduction to your project that can be read in the pop-up 
        * You do not need `<p></p>` for this section- just write your intro
    * `<a href='sites/project-name/project-name.html'>MORE DETAILS</a>` - the link to your html. Only fill in your project folder and html. 
