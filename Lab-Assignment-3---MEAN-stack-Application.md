<!DOCTYPE html>
<body>
<h4>Team Details - Lab Id: 1-1</h4>
<blockquote>
 <p><strong>Name: </strong> Vineetha Gummadi</p>
 <p><strong>Email Id: </strong>vgk9k@mail.umkc.edu</p>
<p><strong>Class Id: </strong>15</p>
 </blockquote>
<blockquote>
 <p><strong>Name: </strong>Vidyullatha Lakshmi Kaza </p>
 <p><strong>Email Id: </strong>vkrwc@mail.umkc.edu</p>
<p><strong>Class Id: </strong>26</p>
 </blockquote>

<h4>Objective:</h4> <ul><li>To create collection in MongoDB to store the user details </li>
<li>Must implement CRUD operations in MongoDB</li>
<li>To use atleast one Node-module related to our project</li>
<li>Application should have good UI</li>
<li>To deploy the application on any cloud services</li></ul>
<h4>Approach:</h4>
<h4>Created the collection for storing the user details</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/mongocollection.png">
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/mongo.png">
<h4>Defined the User_Details Schema  </h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/registerDetailsSchema.png">
<h3>User Registration Request</h3>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/registerRequest.png">

<h5>If Entered Email ID is already present in Database then it throws an error else it saves the details using 'model.save' function. </h5>
<h4>Routing to /register</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/registerApp.png">
<h3>Login Request</h3>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/loginRequest.png">
<h5>On successful login user details will be stored in session storage.</h5>
<h5>If email id is found in DB and password matches, then user successfully login. </h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/loginApp.png">

<h5>On Successful login and loadng the home page- user details will be auto filled in the profile page.</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/userDetails_auto.png">

<h5>User Profile Form can updated</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/update.png">

<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/updateApp.png">

<h5>In user list page all the users are fetched and auto populated</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/userslist_auto.png">

<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/getusersApp.png">

<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/deleteApp.png">

<h3>User Interface Pages</h3>
<h5>Register Page</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/registerpage.png">
<h5>Login Page</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/loginpage.png">
<h5>User List Display in Home Page</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/userListPAge.png">
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/userProfilePAge.png">
<h3>Heroku Deployment</h4>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/herokuDeployment1.png">
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/herokuDeployment.png">


<h4>References:</h4> 
<p><ul><li>Google Vision Text Detection: <a href="https://cloud.google.com/vision/docs/detecting-text">https://cloud.google.com/vision/docs/detecting-text</a></li>

<li>Google Maps: 	<a href="https://www.joshmorony.com/ionic-2-how-to-use-google-maps-geolocation-video-tutorial/">Google Maps: https://www.joshmorony.com/ionic-2-how-to-use-google-maps-geolocation-video-tutorial/</a></li>

<li>	<a href="https://developers.google.com/maps/documentation/javascript/get-api-key">https://developers.google.com/maps/documentation/javascript/get-api-key</a></li>
</ul></p>
<h4>Part 2 Video Link:</h4><a href=" https://www.youtube.com/watch?v=XxPx0EfVrTY&feature=youtu.be">https://www.youtube.com/watch?v=XxPx0EfVrTY&feature=youtu.be</a>

</body>
</html>