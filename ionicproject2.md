                               **ADVANCED SOFTWARE ENGINEERING **
                                    **LAB ASSIGNMENT-5 **

**Team ID:** 5-2 
**Team Members:** 1. Rahul Dhamerla 
                  2.Teja Devarapalli 

**Assignment:** 
1.Create your own firebase account enable authentication using email and password. 

2.Plugin Use at least one Cordova plugin related to your project. 

3.Save the results obtained from the step -2 into any of the cloud services like firebase Real Time Database/storage to the user’s respective account such that when he login again it should display the previously stored data. 

4.Deploy the application to Web/Android/Ionic. 

**Requirements**
HTML5,CSS3,TypeScript,Webstorm,Ionic Lab, Google Firebase

**Implementation**: 
1.Creating an ionic project by using below commands: 
On placing command prompt on project directory. 
Command to create an ionic project: ionic start appname tabs  
blank sidemenu 
Please use the below commands: 
ionic cordova build android

2.We have setup a camera feature on the home page. So, initially we have to install app on the mobile.
 
3.For storing the date firebase storage is used. Firebase is installed by running the below command: 

npm install firebase angularfire2 –save 

4. We have created an account on Firebase and from Firebase console we get the configurations with registered API key. 

**Register**: 
This is the open page after installing the application on android device. This helps the user to register with the required details. After registering with the details the credentials are stored in firebase real time database. 
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/Registerpage.jpeg)

**Login**:
Once the users registered the details, then will be able to sign in with the email and password used while setting up the account. After login the home page is displayed where we have an option to take pictures. These pictures are saved in Google Firebase real time database.
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/Loginpage.jpeg)
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/camera.jpeg)
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/Picture.jpeg)

After finishing the project, we ran below commands: 
Ionic cordova build android 
Then Apk file is generated and it is installed in an android device
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/Application.jpeg)

**Source code**:
**firebase.service.ts**:
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/firebaseservice.PNG)

**homepage.html**:
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/home_html.PNG)

**homepage.ts**:
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/home_ts.PNG)

**Loginpage.html**
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/login_html.PNG)

**Loginpage.ts**
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/login_ts.PNG)

**Registerpage.html**
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/register_htm%3B.PNG)

**Registerpage.ts**
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/register_ts.PNG)

**Firebase storage**
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/firestore.PNG)
![](https://raw.githubusercontent.com/rahuldhar123/ionicproject2/master/source/firebaseauth.PNG)

**Contributions**
**Rahul Dhamerla**
1.Setup Ionic Project 

2.Register page and logic 

3.Added Firebase Configuration
 
4.Documentation 

**Teja Devarapalli**
1.Created and implemented login pages.
 
2.Saving registration details in Firebase. 

3.Validating user login details. 

4.Created home page and implemented ionic cordova camera plugin. 

5.Saving the pictures in Firebase real time database. 
