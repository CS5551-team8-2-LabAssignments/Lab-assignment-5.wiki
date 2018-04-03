**Name: Harish Chandra Jyoshi, Class ID- 09, Team 8-2**

**Technical partner Details:**

 **Name: Sai Nagarjuna Kolla, Class ID- 12, Team 8-2**

**Contribution:**

**Harish: Login/Register with Mongo Database and Web Service with CRUD Operation in Mongo DB (50%)**

**Nagarjuna: Node module (clarifai,Google Geolocation) and UI (50%)**

**Steps for creating Mean Stack Application with Client/Server, Login & Register Page, Mongo Database,CRUD Operations and a module**

**Creating MLab Account**

1. Create a mlab account.
 
2. Create a new database name.

3. Then create a collection and register the user by giving the username and password.

4. Enable the data API in mlab account using Enable data access API.

5. Now we can use the url from the mlab account to connect any third party applications.

**Login,registration and insertion into MongoDb**

1. Create an blank Ionic Application.
 
2. Go to the path of the application that is built.

3. A login and register page with email and passwords as inputs is created.

**Mongo Database**

1. A Node JS Server is created that listens to the application running at localhost with port no 8080.

2. Now in the javascript file where the login and register functionality is executed, the register form details are now
collected from the client and posted it to the register page.

3. In the node js server file that is created earlier, It receives the details posted from the angular JS and passes the data to the mongo database.

4. For inserting the form details, create a collection with database name and post the details.

5. A user can register with the email and password that is stored firebase cloud as well as in  Mongo DB.

6. After registering successfully, the user can login with the email and password  and navigate to the Home Screen

**Restful Service and CRUD Operations in Mongo Database**.

1. In the Mongo DB, for every user registration, a document is created with Email and password.

2. Clarifai web service is used to predict the things and objects in the images requested to API.

3. A user can upload an image. Once the image is uploaded, we can see the image on the homepage.

4. We can get the prediction of the image using the Clarifai Rest API.

5. Once the request has made, the API returns top 20 results in the form of JSON.

6. The results of the JSON data are now stored in the Mongo Database by updating the document.

**Google Geolocation and Clarifai API Node Module**

1. We have used Clarifai API Cordova plugin to form image prediction.

2. We also used the Google Geolocation Cordova plugin to show the users current location.

3. We used the Google geolocation API to get the above details.

4. For google geolocation API to work in ionic we need to install Cordova plugin for ionic.


**Screenshots** 

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/home.js%20ss.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/mongo%20databse.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/login%20page.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/registration%20details%20uploaded%20in%20mlab.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/mongo%20db%20updated.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/mlab%20collection.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/visual%20recognition%20api.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/api%202.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/output.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/output%20uploaded%20into%20collection.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/mongodb%20updated.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/current%20location.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-5/blob/master/Documentation/clarifai%20npm.png)

**References**

1. Stackoverflow

2. Youtube

