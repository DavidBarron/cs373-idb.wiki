#### Using Bootstrap
Bootstrap is an open-source framework that can be used to easily provide web design.  By implementing Bootstrap in your front-end development, you are able to create beautiful web pages.
###### 1. Download Bootstrap  
To implement Bootstrap you will first need to go to http://getbootstrap.com/ and click on "Download Bootstrap".  By doing this, you will be getting the current version which is currently v3.3.5. You will have to unzip the file and place it in your project folder.
###### 2. Import the bootstrap.min.css file  
Set a path to the bootstrap.min.css file in your base HTML file so that Bootstrap CSS may be used.  This link may need to be changed once your site is hosted.
`<link href="dist/css/bootstrap.min.css" rel="stylesheet">`
###### 3. Select a Theme Template
Visit 'http://getbootstrap.com/getting-started/' .  
Pick an example template from the ones listed on this page.  
We initially selected 'http://getbootstrap.com/examples/starter-template/' .  
Once on the template page we inspected the element or viewed the developer source through Google Chrome or Firefox and copied the HTML code into our base HTML file.  
After submitting our first two phases, we decided that we were not happy with the look of our page and revamped a lot of it.  To do so, we selected new templates from `http://startbootstrap.com/`.  We used ended up using templates from this site on the rest of our pages.  Instead of inspecting element or viewing page source and copying all of the html, these templates come with files that can be downloaded and unzipped.  These include css that can be customized as well as a sample HTML file that can be tinkered with the fit your page's needs.
###### 4. Customize Template  
Initially we used a file named general.css and imported that into our base HTML file to customize the design of our pages.  This was used to override the default designs that Bootstrap has for fonts, containers, etc.  
When we decided to revamp our design on all pages, we decided that having one general.css file that all pages used was impractical, especially if we used the same templates, but wanted different styling.  To combat this, we created different css files for specific pages when needed.  If we were only making a minor change, we made the change inline instead.  
  
***

Next: [Web Design](https://github.com/DavidBarron/cs373-idb/wiki/Web-Design)