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

<h3>Node Module</h3>
<h5>We have used ‘nodemailer’ node module to send the emails to the registered user.</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%203/documentation/screenshots/nodemodule.png">
<h5>On successful registration and saving the details in Database. Mail Will be sent to user.
Installed nodemailer: 
// npm install nodemailer --save 
</h5>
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
<p><ul><li>Node Module: <a href="https://nodemailer.com/about/">https://cloud.google.com/vision/docs/detecting-texthttps://nodemailer.com/about/</a></li>

<li>Connecting to MonggoDB and CRUD operations: 	<a href="https://mongoosejs.com/">https://mongoosejs.com/</a></li>

</ul></p>
<h4>Video Link:MEAN Stack Application</h4><a href=" https://www.youtube.com/watch?v=cRpKEYDW9XA&t=42s">https://www.youtube.com/watch?v=cRpKEYDW9XA&t=42s</a>
<h4>Heroku Deployment</h4><a href="https://www.youtube.com/watch?v=xZHLOrbkk0s&t=2s">https://www.youtube.com/watch?v=xZHLOrbkk0s&t=2s</a>
<h4>Application Link- Heroku:  </h4><a href="http://grisly-castle-45369.herokuapp.com/">https://grisly-castle-45369.herokuapp.com/</a>
</body>
</html>