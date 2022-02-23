## Introduction
When working on your project, you will primarily be making changes to your project folder. You will want to pull changes to and from your repository from time to time (see bottom section). But, after forking a new repository, and cloning that repository to your computer, the majority of your work will take place on your local computer making changes with Atom. This guide will outline the steps you can take during a working session. 

## Daily Workflow
The majority of the workflow for this project will take place within your project folder. And most of the editing to the files in your project folder can take place in Atom. Following these steps during a work session will allow you to make these changes while also making sure those changes are available for your partner to see. 

![](https://github.com/msu-anthropology/indian-country/blob/main/wiki/workflow-diagram.png)
*OctoCats borrowed from various artists at [the Octodex](https://octodex.github.com/)*

1. **Fetch & Pull**: click the fetch button at the bottom right of the Atom Window. If there are any differences between your repository and the github.com repository, then the fetch button will change into a pull button. Pull those changes onto your computer before you begin working. <br><br>![]() ++++++ ADD PHOTO
2. **Make Changes**: Edit your HTML page, and photos however you want! <br><br>![]() ++++++
3. **Save**: Atom will not be able to "see" any changes to your HTML unless you save those changes. Addition or deletion of files (including images) and folders will be automatically seen, however. Changes in files you've made will appear yellow in the git panel.
4. **Fetch & Pull**: After you have finished making changes to your repository, fetch and pull again. This is good practice for avoiding accidentally conflicting with changes your partner is making while working at the same time (see next section).
5. **Stage Changes**: Stage the changes that you want to commit (can be all of them). You can select your changes individually to write a commit message for, or you can stage all of your changes at once.
6. **Commit**: After writing a commit message describing your changes, you can press the commit button to finally get your changes, and other details ready to send to your repository. 
    * **Commit Message**: It is important that your commit messages adequately describe your reasoning for your changes. One of the greatest assets of GitHub is your ability to go back into the history of your code, and see why certain changes were made. 
7. **Push*: Once everything is ready, you can push your changes to the github.com repository where your partner will have to pull those changes onto their own computer. 

The cycle can then begin again. Every time you decide to work on your project and commit new changes, you are creating a history of your project that others can go back and see. This is one of GitHub's greatest assets as a project management tool. 

## Conflicts
The main purpose of this workflow is to avoid conflicts with your partner when you are both making changes to the same document (e.g. your project's HTML). If you both make changes to the same line of code without pulling changes onto your computer, then GitHub will tell you there is a conflict. If you do run into a conflict then you will need to: 
1. **Discard Your Changes**: make sure that you first <u>save your work in another file</u>(like a google doc). Then delete the conflicting changes by right-clicking on the conflicting changes in the git panel, and selecting **Discard Changes**. <br><br>![]() ++++++
2. **Fetch and Pull**:  Fetch and pull the changes that your partner(s) made to bring your repository up to date.
3. **Reapply Your Changes**: now you can reapply the changes that you saved earlier into the file. Be careful not to overwrite your partner's hard work, however! This is why communication is very important!

## Pulling changes onto your repository
Before you begin working on your project, you may want to [create a pull request](https://github.com/msu-anthropology/indian-country/wiki/Creating-a-Pull-Request) from your class's repository to yours. This will allow you to absorb any changes made to the original repository onto your forked repository. This is good practice which will allow you to keep up to date. More often than not, however, you can just begin working on your project.