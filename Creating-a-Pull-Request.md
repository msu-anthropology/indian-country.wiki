When you fork a repository, you create a new repository that has a relationship with the original repository. If you want to update your forked repository with changes made to the original repository, or vice-versa, then you will need to create a pull request. Pull requests are also used for the same purposes between branches, which we do not utilize in our classes (see the last section if you are working with branches).

## Creating a Pull Request
To create a pull request, follow these steps:
1. Navigate to one of the repositories that you want to create a pull request for
2. Press the **Pull Request** button<br><br>![](https://github.com/msu-anthropology/indian-country/blob/main/wiki/pull-request-btn.png)
3. Press the **New Pull Request** button<br><br>![](https://github.com/msu-anthropology/indian-country/blob/main/wiki/new-pull-request-btn.png)
4. Check to see that both repositories appear for comparison. If you have changed anything in your repository, then github.com will display those changes as green for additions, and red for deletions 
    * If you have not made any changes to your repo yet, then  this page will appear more blank
    * Your repository and the original repository should automatically be entered as either the base repository or the head repository <br><br>![](https://github.com/msu-anthropology/indian-country/blob/main/wiki/compare-changes.png)
5. Decide which way you want to face the pull request. The pull request should automatically want to pull your changes onto the original repository, but you can decide to pull changes from either repository onto the other (see sections below).
    * Essentially, the base will absorb the changes of the head
    * Keep the branches on "main" (unless you have a specific branch in mind)
6. If you are satisfied with your code, and the direction of the pull, then go ahead and press the **Create pull request** button.
7. In the new pull request page, enter an appropriate title and description. "Turning in work from x and y" works fine for a description and title, though details are always appreciated. 
    * You can also assign reviewers, projects, and other information to your pull request in order to help the person reviewing it to understand your request. You do not have to do any of this extra work, though you may feel free to assign your GA to this pull request.<br><br>![](https://github.com/msu-anthropology/indian-country/blob/main/wiki/test-pull-request.png)
8. Click the **Create pull request** button again. 

You will be brought to the page for your newly created pull request. It is now up to the person with the base repository to either accept or deny the pull request. If the pull request is accepted, changes will be incorporated into the base repository. If the pull request is denied, then you have been rejected. More likely, however, your GA will comment on your pull request and you will have to fix changes to your code before the pull request is accepted. 

## Pull Request Directions

### From your Forked Repository to the Original Repository
This is how you will "turn in your work". You will create a pull request asking for the changes you made to your forked repository, to be reflected in the original repository for your class. 
1. Follow the steps above to create a pull request
2. When you get to step 5, make sure that the base repository is the original repository ("msu-anthropology" for our class)
3. Then make sure that the head repository is your forked repository (it will have one of your usernames in it)
4. Finish the rest of the steps for a pull request

![](https://github.com/msu-anthropology/indian-country/blob/main/wiki/pull-to-original.png)

### From the Original Repository to Your Forked Repository
Changing the pull request direction will allow you to pull changes to the original repository onto your forked repository. This is great for is the original repository is updated, and you want those updates in your repository. It is also great for pulling all of the changes that your classmates are making to the repository, onto your fork. The direction is simply the opposite:
1. Follow the steps above to create a pull request
2. When you get to step 5, <u>make sure that the base repository is your forked repository</u> (it will have one of your usernames in it)
3. You will have to click the **compare across forks** texts to be able to look at other forks now. 
4. Then <u>make sure that the head repository is the original repository</u?> ("msu-anthropology" for our class)
5. Finish the rest of the steps for a pull request
6. Approve the pull request (assuming no conflicts)

![](https://github.com/msu-anthropology/indian-country/blob/main/wiki/pull-to-fork.png)

Since you are the one pulling data onto a repository that you own, you will have to approve the pull request in order for changes to be seen. 

## Pull Requests Between branches
You can also perform pull requests between branches of the same repository, or even between different branches of different repositories. Branches are super useful when you are working on many different aspects of the same project, but for our small project we do not use branches to avoid potential confusion. 

If you do want to perform pull requests between branches, however, then follow all the steps for a pull request, but select specific branches to compare. If you are performing pull requests between branches of the same repository, then the head repository space will disappear because there is no head repository. In that case you would just be selecting a "base" branch and a "compare" branch. 

![](https://github.com/msu-anthropology/indian-country/blob/main/wiki/pull-branches.png)