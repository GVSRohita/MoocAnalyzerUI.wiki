# MOOC Content Analysis and Evaluation 
## Team - 6 
### Rohita Goparaju 08 
### Madhuri Sarda 21 
### Sahaja Adavelli 01 
### Udaya Byreddy 03 

## Idea of the project:
MOOCs (Massive open online courses) are widely being used in today's world. This project began on the idea of making the MOOC content much better for both the end users as well as the admins.
 
## Project Objective: 
The objective is on the User based emotion analysis while he/she is watching a MOOC video. For the analysis report, we worked on two main focus areas:
* The sentiment analysis of the end user watching the video.
* The admin of the MOOC getting the cumulative analysis of all the end user's emotion thereby knowing how the content developed by him/her is?

## Project Implementation:
There are two perspectives in the application. One is from the user's perspective and the other from the admin's perspective. Firstly, let us see how the implementation is done from the user's perspective.

## Output Pages: 
**Register:** 

The user can register using a valid email and password.
<img width="1080" alt="register" src="https://user-images.githubusercontent.com/22124420/70401311-b5246f80-19f4-11ea-8b5d-768d5c27e883.PNG">


**Login:** 

Here, the user can login with the registered credentials
<img width="1080" alt="login" src="https://user-images.githubusercontent.com/22124420/70401318-b5bd0600-19f4-11ea-8aa8-09a0966cc0da.PNG">

**Home:**

The home page has the video embedded in it. And, once the user logins into the home page the camera enables and starts clicking the pictures once the video is started. There are 10 data points in it where the pictures are clicked and thereby the emotion details are stored in the firebase database.
<img width="1080" alt="home" src="https://user-images.githubusercontent.com/22124420/70401316-b5bd0600-19f4-11ea-82e9-e5ebb833c3fc.PNG">

**Graph Page:**

The graph page displays the graph of the end user's emotions captured and shows them cumulatively in a line graph. Also, user can see individual emotions by selecting only the respective he/she wants to see in the graph metrics.
<img width="1080" alt="graph-user" src="https://user-images.githubusercontent.com/22124420/70401315-b5246f80-19f4-11ea-897a-9227fb198f42.PNG">

### Admin Module:

Secondly, let's see how the application works from the admin's perspective.

**Login:**

There is a certain credential given to the admin from where he/she only can login if admin.

<img width="1080" alt="login-admin" src="https://user-images.githubusercontent.com/22124420/70401320-b5bd0600-19f4-11ea-97c3-c5b305cf4833.PNG">

**Home:**

Once the admin logins he/she can know the graphical representation of how the content he delivered reached the users.

<img width="1080" alt="graph-admin" src="https://user-images.githubusercontent.com/22124420/70401314-b5246f80-19f4-11ea-9135-c4fd82eeb762.PNG">

## Additional information:
**More Info:** 

 You can see more information about the application in the project.

<img width="1080" alt="more info" src="https://user-images.githubusercontent.com/22124420/70023163-2333e700-155c-11ea-8b7b-04878ac75ecb.PNG">
<img width="1080" alt="more info2" src="https://user-images.githubusercontent.com/22124420/70023164-2333e700-155c-11ea-8235-d01aa28944f3.PNG">
<img width="1080" alt="more info3" src="https://user-images.githubusercontent.com/22124420/70023165-2333e700-155c-11ea-8d3e-6a4bb2b4ad17.PNG">

**About us:** 

Mail us for more ideas, questions or comments.

<img width="1080" alt="team" src="https://user-images.githubusercontent.com/22124420/70401312-b5246f80-19f4-11ea-851f-84b6243ca71d.PNG">

## Functionalities implemented:

* **_User and Admin Authentication_**
* **_Firebase Storage_**

<img width="1080" alt="firebase" src="https://user-images.githubusercontent.com/22124420/70401313-b5246f80-19f4-11ea-97cf-45aa5ba35094.PNG">

* **_Youtube Player Integration_**
* **_Camera Integration_**
* **_Service calls to Face API using node_**
* **_Graph Display of Emotions_**

## Deployment:

The application is deployed in Heroku under this url: http://mooc-analyzer.herokuapp.com
Anyone can access this application. Please let us know if any additional knowledge in this area. We would be happy to know more on this area and would love to work a lot on it in future.

## Future Implementations:

This application has a lot of focus areas where it can be developed in the future:
* It can be implemented in the classroom-based environment.
* It has wide range of applicability other that the education system, like the entertainment industry.
* It can be used to categorize the videos based on the content the video provides like: Kids, Adults, etc.
* It does not stop here. It goes on and on and on.......

## Responsibilities: 
* Rohita: Created the user database structure in firebase database. Storing the information related to the user’s photos clicked which the user watches in the database. Showing the graph based on the emotions detected. Also, worked on the styling of the application. 
* Working on the admin functionality where the video admin can see the cumulative emotions of all users
* Madhuri:  Worked on the camera integration clicked pictures at respective places and worked on the service integration
* Sahaja: Focused on U.I. changes wherever needed and worked on the integration part
* Udaya: Worked on the admin functionality

## Code reference:

The code for the increment is found in github here: https://github.com/GVSRohita/MoocAnpalyzerUI 

### Videos related to the project can be found here:
https://www.youtube.com/watch?v=pcdSK1f2X-w&feature=youtu.be
https://www.youtube.com/watch?v=DhPHqkXOlAk&feature=youtu.be
https://www.youtube.com/watch?v=ZmounGNM12M&feature=youtu.be
