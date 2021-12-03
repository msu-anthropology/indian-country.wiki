# Working with your Project folder in Indian Country
Now that you have had an introduction to GitHub, GitHub Desktop, and Atom; We can go more into depth on your project folder. Your project folder is where you and your partner(s) will create and edit your digital essay (in HTML), and add images that are referred to your your project file. Don't worry if this sounds complicated. This process is essentially the same as typing an essay in word, you just have to follow a few more rules and be a bit more explicit about telling the computers what it is you want them to do. 

## _Markup Language_
HTML is a markup language. It is a way of writing that allows a machine to read what you have written. For instance, if I say I want this word in quotes bolded, "pangolin", you will understand what should be bolded. A computer, however, will have no idea that we want to tell it to do something. A markup language like HTML was created for computers so that they would understand certain commands, like this that we want to tell computers. So, when I give a computer a .html file with the following command: "`<b>pangolin</b>`", it understands that it needs to display "**pangolin**" for that .html file. 

With this in mind, and from what you have learned from your codeacademy.com lessons, let's take a second look at some of the code in our indian-country repositories: 
1. Go to your <i>project-name</i>.html file in your project folder using atom and take special note of the following code:
    * The `<title>` tag  on line 10 encloses the title of your document. This will be what displays in the tab of your web browser for your web page. 
    * Notice the `<body>` tag on line 22. There is also an enclosing `</body>` tag at the end of the file. All of the content that is displayed on your web page will be found here. Inside of the body tag, there is already some code to get you started:
      * There are a couple of `<div>` tags. These tags define a division or section of the HTML document. All you have to do is make sure that all of your content is within the following division tags: `<div id="detail">` on line 30, and `</div>` on line 48 (this will be pushed down as you add in your own code). 
      * `<h1></h1>` are used to create headings using text within the opening and closing tags. Can be made into smaller sub headings like `<h2></h2>`, `<h3></h3>`, and so on. Great for organizing and structuring the information in your HTML essay. 
      * `<hr>` - Defines a thematic line break in an HTML page - great for shifting topics.
      * `<p></p>` - will treat text entered between these two tags as normal text to be displayed in its own paragraph. 
      * `<a href="#" rel="citation" data-toggle="popover" data-content="">link</a>` - The `<a>` tag defines text as a hyperlink. This particular code also has some additional information inside of it. 
        * `href="#"` - allows you to refer to the link that you want to link your text to. For instance, if we replace `#` with `https://msu-anthropology.github.io/indian-country/`, it would create a [link](https://msu-anthropology.github.io/indian-country/) to the original Indian Country Repository. 
        * `rel="citation"`, `data-toggle="pop-over"`, and `data-content=""` all tell the machine to format this link as a citation with a pop-over. What this means is that we have used CSS (will get to this later) to tell the computer that there is a particular style that we want the link to look like, and that we want content to appear when we hover our mouse over the link. For instance, if we replace `data-content=""` with `data-content="Original Indian Country Repository"`, then our <a href="https://msu-anthropology.github.io/indian-country/" rel="citation" data-toggle="popover" data-content="Original Indian Country Repository">link</a> will have a pop-over with those words in it.
      * `<br>` - This break tag creates a line break with empty space. This is useful if you want to create some space between two different objects in your .html file. Notice that like with the `<hr>` tag, you do not need a closing `</br>` tag. 
2. Now look at the example file: _gebel-el-haridi.html_
    1. In Atom, Find the html for this project in the **site** folder and open it.
    2. Now open the HTML file in your web browser from your computer files (documents -> github -> indian country repo -> sites -> right click _gebel-el-haridi.html_ -> open with web browser)
    3. Compare the file in atom to your web browser side-by-side: think about how the what appears the webpage is related to what is written in the code.
        * Especially notice how what is written in tags is translated to what appears on the screen.
3. Now try making some changes to your <i>project-name</i>.html based on what you've learned.
    * Don't forget the workflow for Atom! - Avoid conflict as much as possible: collaborate with your partner to make sure you are not making changes to the same line of code, and fetch/pull often. 
    * Change something like the title of the page, or add in a paragraph.
    * Save your changes
    * Open the file using your web browser (documents -> github -> indian country repo -> sites -> right click <i>project-name</i>.html -> open with web browser)
4. After you feel a bit more confident making changes to your HTML, try adding some images in the next section below!

## _Images in HTML_
### Adding Images Into Your Project
* Adding images to your website is initially done locally by moving files around on your computer (not through Atom): 
    1. Download the images you want to use onto your local computer
        * Image titles should not have any spaces
          * **OK**: site-map.jpg or sitemap.jpg 
          * **Not OK**: Site Map.jpg
    2. Open your GitHub img folder in file finder/explorer by going to: Documents ->  GitHub -> indian-country-ss22 -> sites -> project-name -> img 
        * _There is one image that has already been placed there. You can practice with this image or delete it and add your own_
    3. Find your downloaded image (or use the example image) and place it in the image folder for your project which you opened in step 2. You can copy/paste or drag them into your folder, and atom will automatically update telling you an image has been placed in that folder.
        * _Just a reminder: you are dragging images to the folder on your computer using your file finder/explorer, not Atom
Remember that the GitHub folder is connected to the internet!  Do not add anything that you don’t want ending up on the internet and do not move this folder’s location – i.e. DO NOT put the GitHub folder onto your desktop!!
Go back to Atom and make sure the photos are now listed in your img folder
Should see added images in your unstaged changes section in the git tab
Follow this basic layout/code for linking your new photo(s) into your .html page:
<figure style="float: right; width: 35%; padding-left: 20px; padding-bottom: 5px;">
<img src=”img/site-map.jpg” width=”100%” />
<figcaption><a href=”#” rel=”citation” data-toggle=”popover”     data-content=”This is where you will put your photo title,     attributions, and date accessed that will show up when you click     on the blue lettering”>Image 1</a> - “This is the actual photo caption that will appear below the image – should be brief.”</figcaption>
</figure>

### Things to Remember When Adding/Linking Your Photos
 