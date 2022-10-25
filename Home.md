# [08/22/22](https://github.com/BearcatResidentConnect/BRC/issues/1) - Team Meeting 9:00 AM

Had a Stand up meeting with the client and discussed the project and finalized the project. Also finalized the functionalities project and also the technical requirements for the project.

# [08/29/22](https://github.com/BearcatResidentConnect/BRC/issues/1) -  Team Meeting 9:00 AM

Finalized the project and the basic prototypes required for frontend and backend and also started to work on the database. Also confirmed the technical requirements for the project. First, we thought of using react for the frontend but as it is a time taking process we thought of using angular. And also decided to use Python for the Backend code and for the database we are using SQL Alchemy ORM.

# [09/05/22](https://github.com/BearcatResidentConnect/BRC/issues/1) -  Team Meeting 9:00 AM

We started working on the login registration page and the font color for the login and registration page. We have finalized the entities for the database and created a sketch for the database.

# [09/12/22](https://github.com/BearcatResidentConnect/BRC/issues/1) - Team Meeting 9:00 AM

We started implementing User model mapping in Python. And integrated both backend and frontend. Started writing python code for the database entities. Implementing test cases for our application. 

# [09/19/22](https://github.com/BearcatResidentConnect/BRC/issues/1) - Team Meeting 9:00 AM

we started Working on Unit Testing and React Hello world App and some React Tutorials also improved test coverage and also worked on the Integration of UI with the Backend Integrating registration API in angular Input and Output schemas. Writing validations for login signup page

# [09/26/22](https://github.com/BearcatResidentConnect/BRC/issues/1) - Team Meeting 9:00 AM (Workshop)

In the workshop, we discussed the technical stuff of our project. We discussed angular, Fast API, and python for SQL Alchemy ORM. About angular Narendra and Nikhil have discussed the key components of angular routing and why we are using angular.
In Fast API Shashank and Manikanta have discussed the key components of Fast API an example with code written in it and also unit testing.
In SQL Alchemy ORM Ramu has discussed why we are using ORM for our project and also the python code for the database entities.

# [10/03/22](https://github.com/BearcatResidentConnect/BRC/issues/1) - Team Meeting 9:00 AM (MID-1)

In the 1st mid-term we have shown the functionalities of our project. Narendra and Nikhil have shown the Registration form and form validations Routing. And also designed 
Shashank has discussed SQL Alchemy and also the python code for the database entities.
Ramu has shown the code for the login and registration page. has 
Manikanta has done the unit testing and code for the test login.

# [10/10/22](https://github.com/BearcatResidentConnect/BRC/issues/1) - Team Meeting 9:00 AM

In the last meeting with the client, we discussed and showed fixing the Database Issue with the Postings API and the layout design and solving issues in the database.
Our client has given some action items that to be completed by the next sprint meeting 
1) Table of contents
2) Wikipedia
3) Deploying DB Heroku
4) Custom Filters like user requirements for rental properties 
We have completed it according to the client's advice.

# [10/17/22](https://github.com/BearcatResidentConnect/BRC/issues/1) - Team Meeting 9:00 AM

Ramu started working on the Integration issues and started working on User postings APIs and the remaining part of the code as part of the backend. Narendra started working on Getting token from the service end for valid user login and sending tokens to the header. Shashank As a part of the database working on input and output schemas for database API and updating wiki and added hyperlinks and table of contents. Manikanta started working on API health checking. Nikhil is working on solving design issues.
    
        Action Item by client
The client has been given a task to work on Amazon relational database service (1 product) for 12 months (20 gigs of data storage) Amazon dynamo Database on which Ramu and Manikanta are working

Another action item given by the client is to update WIKI by adding hyperlinks table of contents and back-to-top hyperlinks.

# [10/24/22](https://github.com/BearcatResidentConnect/BRC/issues/1) - Team Meeting - 9:00 AM

In the last sprint meeting we have given some of the action items by the client that should be completed by the next sprint meeting.

 Action Items given:


1. Separate subject from body with a blank line
1. Do not end the subject line with a period
1. Capitalize the subject line and each paragraph
1. Use the imperative mood in the subject line
1. Wrap lines at 72 characters
1. Use the body to explain what and why you have done something. In most cases, you can leave out details about how a change has been made.

<button onclick="topFunction()" id="myBtn" title="Go to top">Top</button>

#myBtn {
  display: none; /* Hidden by default */
  position: fixed; /* Fixed/sticky position */
  bottom: 20px; /* Place the button at the bottom of the page */
  right: 30px; /* Place the button 30px from the right */
  z-index: 99; /* Make sure it does not overlap */
  border: none; /* Remove borders */
  outline: none; /* Remove outline */
  background-color: red; /* Set a background color */
  color: white; /* Text color */
  cursor: pointer; /* Add a mouse pointer on hover */
  padding: 15px; /* Some padding */
  border-radius: 10px; /* Rounded corners */
  font-size: 18px; /* Increase font size */
}

#myBtn:hover {
  background-color: #555; /* Add a dark-grey background on hover */
}
// Get the button:
let mybutton = document.getElementById("myBtn");

// When the user scrolls down 20px from the top of the document, show the button
window.onscroll = function() {scrollFunction()};

function scrollFunction() {
  if (document.body.scrollTop > 20 || document.documentElement.scrollTop > 20) {
    mybutton.style.display = "block";
  } else {
    mybutton.style.display = "none";
  }
}

// When the user clicks on the button, scroll to the top of the document
function topFunction() {
  document.body.scrollTop = 0; // For Safari
  document.documentElement.scrollTop = 0; // For Chrome, Firefox, IE and Opera
}
