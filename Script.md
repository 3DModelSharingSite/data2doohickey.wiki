Introduction:
Introductions: Good evening ladies and gentlemen my names Josh and along with my partners Alexandra and Ricky we are Data2Doohickey.
 
About: Data2Doohickey is a design community for sharing and discovering 3D printable objects. This application was made using the Spring Boot framework on the back-end along with Thymeleaf, javascript, bootstrap, and custom CSS on the front-end. 
 
Home page: When you first visit the site you’ll be greeted  by our home page. Which displays the core mission of the site. (to share, discover, and download) We allow users to share their own custom made doohickeys by uploading them to our site which in turn allows others to explore our site and discover doohickeys that they would be interested in. Which brings us to our final function which is downloading.
 
Explore page: The explore page would be the main page on our site which shows all the user uploaded doohickeys and allows users to favorite a doohickey. As well as display the amount of time a user has viewed or downloaded it. If you click on the doohickey on the explore page you will be redirected to the doohickey show page.
 
Show page: Here on the doohickey show page the user will get detailed information on the doohickey itself. Including the name, description, category tags and the ability to download the .stl files for the doohickey. 
*shows usability* on home page -> explore page -> show page* without logging in.

 
*Passes to Alexandra*
 
User login:
 
Registration: Here we have the registration form, all fields in this form, and across the application are locked down with HTML5 attributes. Our use of such technologies balances both a low memory footprint as well as security. The fields you are seeing here are bound to the many Java models on the backend. When any of these forms are submitted, Spring automatically constructs the bound model.
 
Logging in: For the sake of time we will be logging in as a pre-existing user. Upon logging in you will be redirected to the profile page. 
 
Profile and Searching:
 
Profile page: Upon redirection, you will see your user information including all the doohickeys you have uploaded. As a user, you can click on each individual doohickey to edit the information, or delete the post altogether.
 
Searching for doohickeys: With the search function a user can find a doohickey based on a keyword search which will pull results that not only have the searched term  in their name but also in the description or as a category tag.
 
*deletes example doohickey*
 
Creating and Implementing:
*passes to Ricky*
 
Creating a doohickey:Now that we’ve deleted a doohickeys. Let’s create a new one. The Creation of a doohickey involves 4 parts, the title, description, tags, and of course, the model file itself. The file is uploaded using FileStack, passing your doohickey to our Amazon S3 bucket for storage, where it’s given a lifecycle of 2 days. Once you click the “Save” button, the doohickey is then officially    created and using a custom Spring service to connect to Amazon’s S3 API we then move the model file to a different folder for permanent storage, and save the new location to our database.
 
Conclusion: 
 
Now that we’ve walked through sharing, discovering, and downloading models using Data2Doohickey. That concludes our presentation once again my names Ricky Davis, this is Alexandra Fossum, and Josh Ramos. We look forward to talking more in depth about our presentation and our experiences at Codeup over at table __. Thank you!
