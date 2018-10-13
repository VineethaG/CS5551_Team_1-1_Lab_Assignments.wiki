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

<h4>Objective:</h4> <ul><li>To develop a Mashup application in Ionic. </li>
<li>Should Implement 2 Web Services - We have implemented Google Vision API, Four Square API and Google Map API</li>
<li> Cordova plugins -  Used Camera and Geo-location</li></ul>
<h4>Approach:</h4>
<p>Used Ionic 3</p>
<h5>Google Vision API:</h5>
<h5>home.html:<h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshost/home_html.png"/>
<h6>When Take Picture button is clicked "Capture" function will be called and take the picture using Camera.</h6>
<h5>Requesting the Google Vision API: For detecting the text in a Image</h5>
<h6>The obtained picture from camera is passed into requesting body</h6>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshost/request_API.png"/>
<h5>API Response Format</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshost/textResponse.png">
<h5>Displaying Response:</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshost/displayingResponse.png">
<h5>Home Page</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshost/GoogleApi_UI.jpeg" width="50%" height="50%" >
<h5>Web Service 2: Foursquare API: Displayed the 5 Medical Stores near to our location depending on Lattitude & Logitude of current location in COntact Page</h5>
<h5>Conatct.html</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshost/fourSquare_Html.png">

<h6>On Loadingthe Contact Page, Current location id obtained using Geo location plugin</h6>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshost/fourSquare_ts.png">

<h5>Google Maps API: To diaply Google Map</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshost/index_html_google_maps_API.png">
<h5>Contact Page:</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshost/locate_UI.png">

<h5>To show Map in UI</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshost/showMap_googleApi.png">
<h5>To add Markers</h5>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshost/set%26addMarkers_ts.png">

<p>Unit Test Cases:</p>
<img src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshot/karma_outpu.png">
<ig src="https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/documentation/lab2_Screenshot/karma_js.png">
</body>
</html>