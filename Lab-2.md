Name:      **Vidyullatha Lakshmi Kaza**

Class ID:  **26**

Email ID:  **vkrwc@mail.umkc.edu**

# PART-1

## Login and Registration Activity

**The main aim of the application is to have a SignUp and Login activity by using the cloud services like Firebase for the Real Time storage. Firebase is a cloud service provider.**

### Steps for adding Firebase to our project

Firebase.google.com -> New Project -> Firebase Panel -> Android Icon 

We can get the package name from AndroidManifest.xml file. Copy the package name and paste it here and then click on Add App.

When we click Add App, a file named google-services.json will be downloaded. We need to paste this file inside app directory of your project. 

Project level build.gradle file and modify it as follows.

![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/gradle_project.PNG)

App level build.gradle file is as follows.

![]( https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/gradle_app.PNG)

Now sync your project with Gradle.

## Adding Firebase Authentication

We are building a user registration application, we need to add Firebase Authentication to our project. For this go inside app level build.gradle file and inside dependencies block, add the following line.

![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/gradle_app%20-%20Copy.PNG)

## Enabling Email/Password Authentication
Firebase panel -> Develop -> Auth
 
Set Up Sign In Method -> Email/Password ->Enable -> Save.

## Creating User Signup Form
Now we will create a form in our activity from where user can Sign Up to our app.

![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/activity_main.PNG)

The above code will generate the following UI.
 
![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/SigninScreen.PNG)

## Understanding Firebase Signup
This is the main part of our Android Firebase project. 
### Step #1
First we will define a FirebaseAuth object. Then inside method onCreate() we will initialize this object. See the following code snippet.

![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/MainActivity.PNG)

### Step #2
Now we will call the method createUserWithEmailAndPassword() from the FirebaseAuth object. This method take two String parameters for email and password. And we attach a OnCompleteListener on it to check the task is completed or not.

![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/firebaseCreate.PNG)

## Implementing Firebase Signup

Add internet permission to your AndroidManifest.xml file.

![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/AndoidManifest.PNG)

Now run the application. 

![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/RegisterScreen.PNG)


## Home Activity

Implemented the facial recognition which determines the Age, Gender & Emotion using Microsoft Cognitive Facial Recognition 
API. Code that has been implemented to achieve the aforementioned is as follows,

WebView which displays the functionality of our script.
![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/ActionActivity.PNG)

XML layout of the functionality 
![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/activity_action.PNG)

Data retrieval has been performed using ajax call as shown,
![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/CognitiveCode.PNG)

Logout functionality has even been implemented, 
![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/CognitiveScreen.PNG)

Clicking the Find Out! button Interprets the image and fetch the Facial data (Age, Gender & Emotions)  using Cognitive API
![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/CognitiveOutput.PNG)


## Compass Activity

Mobile sensor has been used to determine the directions, Code as follows,
![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/CompassActivity.PNG)

XML layout code as follows,
![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/activity_compass.PNG)

Implementation,
![](https://github.com/VineethaG/CS5551_Team_1-1_Lab_Assignments/blob/master/Lab%20Assignment%202/Part-1/Documentation/CompassAppScreen.png)


Video Link
https://youtu.be/ORqytc5UsUc
