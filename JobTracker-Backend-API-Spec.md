<!-- Output copied to clipboard! -->

<!-----
NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 1.799 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β31
* Wed Oct 27 2021 06:50:35 GMT-0700 (PDT)
* Source doc: JobTracker_API_Specification
* Tables are currently converted to HTML tables.

WARNING:
You have 8 H1 headings. You may want to use the "H1 -> H2" option to demote all headings by one level.

----->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 1; ALERTS: 0.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p>
<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>



# Job Tracker: API Spec

CS 467: Online Capstone, Fall 2021

**	Backend URL: http://149.28.113.234:5000**


# Data Model

The app stores two kinds of entities in Datastore, JobApps and Users.


## JobApps


<table>
  <tr>
   <td><strong>Property</strong>
   </td>
   <td><strong>Data Type</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>id
   </td>
   <td>Integer
   </td>
   <td>The id of the jobapp, automatically generated
   </td>
  </tr>
  <tr>
   <td>user_id
   </td>
   <td>String
   </td>
   <td>ID of the User (align with user_id in the users data model)
   </td>
  </tr>
  <tr>
   <td>company
   </td>
   <td>String
   </td>
   <td>Name of the company where submitting a job application
   </td>
  </tr>
  <tr>
   <td>role
   </td>
   <td>String
   </td>
   <td>Position/role being applied to 
   </td>
  </tr>
  <tr>
   <td>application_date
   </td>
   <td>String
   </td>
   <td>Date of submitting the job application
   </td>
  </tr>
  <tr>
   <td>location
   </td>
   <td>String
   </td>
   <td>Location of job opportunity 
   </td>
  </tr>
  <tr>
   <td>description
   </td>
   <td>String
   </td>
   <td>Description of the role
   </td>
  </tr>
</table>


_To be decided: Add skills/contacts to the JobApps entity (as lists)  or create their own entities. _


## Users


<table>
  <tr>
   <td><strong>Property</strong>
   </td>
   <td><strong>Data Type</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>id
   </td>
   <td>Integer
   </td>
   <td>The id of the user, automatically generated
   </td>
  </tr>
  <tr>
   <td>email
   </td>
   <td>String
   </td>
   <td>User email 
   </td>
  </tr>
  <tr>
   <td>password
   </td>
   <td>String
   </td>
   <td>Password - saved down with bcrypt to datastore
   </td>
  </tr>
</table>



# Create a User

Allows you to create a new user.


```
POST /auth/signup
```



## Request


### Path Parameters

None


### Request Body

Required


### Request Body Format

JSON


### Request JSON Attributes


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Required?</strong>
   </td>
  </tr>
  <tr>
   <td>email
   </td>
   <td>User email 
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td>password
   </td>
   <td>User password
   </td>
   <td>Yes
   </td>
  </tr>
</table>



### Request Body Example


```
{
   "email": "test@email.com",
   "password": "test1234"
}

```



## Response


### Response Body Format

JSON


### Response Statuses


<table>
  <tr>
   <td><strong>Outcome</strong>
   </td>
   <td><strong>Status Code</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Success
   </td>
   <td>201 Created
   </td>
   <td>Returns saved data
   </td>
  </tr>
  <tr>
   <td>Failure
   </td>
   <td>400 Bad Request
   </td>
   <td>Data not formatted properly
   </td>
  </tr>
</table>



#### Success


```
Status: 201 Created
{
   "email": "test@email.com",
   "password": "$2b$10$ttmdx1s5IGfIN6pwRo9PjOumcAtHFm1LhbQwKx68Ot2i604KA96vy",
   "_id": "61776014684063030f1bf452",
   "__v": 0
}

```



#### Failure


```
Status: 400 Bad Request
{
   "error": "Data not formatted properly"
}

```



# Login a User

Allows you to login a user after authentication


```
POST /auth/login
```



## Request


### Path Parameters

None


### Request Body

Required


### Request Body Format

JSON


### Request JSON Attributes


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Required?</strong>
   </td>
  </tr>
  <tr>
   <td>email
   </td>
   <td>User email 
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td>password
   </td>
   <td>User password
   </td>
   <td>Yes
   </td>
  </tr>
</table>



### Request Body Example


```
{
   "email": "test@email.com",
   "password": "test1234"
}

```



## Response


### Response Body Format

JSON


### Response Statuses


<table>
  <tr>
   <td><strong>Outcome</strong>
   </td>
   <td><strong>Status Code</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Success
   </td>
   <td>200 OK
   </td>
   <td>Valid password - login success
   </td>
  </tr>
  <tr>
   <td>Failure
   </td>
   <td>400 Bad Request
   </td>
   <td>Data not formatted properly
   </td>
  </tr>
  <tr>
   <td>Failure
   </td>
   <td>400 Bad Request 
   </td>
   <td>Invalid password 
   </td>
  </tr>
  <tr>
   <td>Failure
   </td>
   <td>401 Unauth
   </td>
   <td>User does not exist 
   </td>
  </tr>
</table>



#### Success


```
Status: 201 Created
{
   "message": "Valid password"
}

```



#### Failure


```
Status: 400 Bad Request
{
   "error": "Data not formatted properly"
}
OR
{
   "message": "Invalid password"
}
Status: 401 Bad Request
{
   "error": "User not found"
}

}
```



# Create a JobApp

Allows you to create a new job application.


```
POST /jobapps
```



## Request


### Path Parameters

None


### Request Body

Required


### Request Body Format

JSON


### Request JSON Attributes


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Required?</strong>
   </td>
  </tr>
  <tr>
   <td>user_id
   </td>
   <td>ID of the User (align with user_id in the users data model)
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td>company
   </td>
   <td>Name of the company where submitting a job application
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td>role
   </td>
   <td>Position/role being applied to 
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td>application_date
   </td>
   <td>Date of submitting the job application
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td>location
   </td>
   <td>Location of job opportunity 
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td>description
   </td>
   <td>Description of the role
   </td>
   <td>Yes
   </td>
  </tr>
</table>



### Request Body Example


```
{
   "user_id": "61789280c0eca175a94eceaa",
   "company": "Toyota",
   "role": "Manager",
   "application_date": "12/12/2021",
   "location": "Austin, Texas",
   "description": "New opp"
}

```



## Response


### Response Body Format

JSON


### Response Statuses


<table>
  <tr>
   <td><strong>Outcome</strong>
   </td>
   <td><strong>Status Code</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Success
   </td>
   <td>201 Created
   </td>
   <td>Return back the saved result
   </td>
  </tr>
  <tr>
   <td>Failure
   </td>
   <td>400 Bad Request
   </td>
   <td>Data not formatted properly
   </td>
  </tr>
</table>



#### Success


```
Status: 201 Created

{
   "user_id": "61789280c0eca175a94eceaa",
   "company": "Toyota",
   "role": "Manager",
   "application_date": "12/12/2021",
   "location": "Austin, Texas",
   "description": "New opp",
   "_id": "61789a8fc0eca175a94ecec6",
   "__v": 0
}

```



#### Failure


```
Status: 400 Bad Request
{
   "error": "Data not formatted properly"
}

```



# Get a JobApp

Allows you to get an existing job application. Note every job application belongs to a specific user, only require jobapp_id as parameter as this will provide us the user_id. 


```
GET /jobapps/:jobapp_id
```



## Request


## Path Parameters


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>jobapp_id
   </td>
   <td>ID of the jobapp
   </td>
  </tr>
</table>



### Request Body

None


## Response


### Response Body Format

JSON


### Response Statuses


<table>
  <tr>
   <td><strong>Outcome</strong>
   </td>
   <td><strong>Status Code</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Success
   </td>
   <td>200 OK
   </td>
   <td>Return the jobapp
   </td>
  </tr>
  <tr>
   <td>Failure
   </td>
   <td>404 Not Found
   </td>
   <td>No jobapp exists with this id 
   </td>
  </tr>
</table>



### Response Examples


#### Success


```
Status: 200 OK

{
   "_id": "61789a8fc0eca175a94ecec6",
   "user_id": "61789280c0eca175a94eceaa",
   "company": "Toyota",
   "role": "Manager",
   "application_date": "12/12/2021",
   "location": "Austin, Texas",
   "description": "New opp",
   "__v": 0
}

```



#### Failure


```
Status: 404 Not Found
{
   "error": "jobapp_id does not exist"
}

```





# List all JobApps Per User

List all the job applications per user 


```
GET /users/:uid/jobapps
```



## Request


### Path Parameters


### Path Parameters


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>User_id (uid)
   </td>
   <td>ID of the User 
   </td>
  </tr>
</table>



### Request Body

None


## Response


### Response Body Format

JSON


### Response Statuses


<table>
  <tr>
   <td><strong>Outcome</strong>
   </td>
   <td><strong>Status Code</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Success
   </td>
   <td>200 OK
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Failure
   </td>
   <td>404 Not found
   </td>
   <td>User ID does not exist
   </td>
  </tr>
</table>



### Response Examples


#### Success


```
Status: 200 OK

[
   {
       "_id": "617888a3766a04920edbd6bb",
       "user_id": "61789280c0eca175a94eceaa",
       "company": "Audi",
       "role": "Engineer",
       "application_date": "10/2/2020",
       "location": "Portland, Oregon",
       "description": "Nice automotive culture",
       "__v": 0
   },
   {
       "_id": "617895eec0eca175a94eceb3",
       "user_id": "61789280c0eca175a94eceaa",
       "company": "Toyota",
       "role": "Manager",
       "application_date": "12/12/2021",
       "location": "Austin, Texas",
       "description": "New opp",
       "__v": 0
   }
]

```



#### Failure


```
Status: 404 Not Found
{
   "error": "user_id does not exist"
}

```



# Delete a JobApp

Allows you to delete a job application. Deleting a job application does not impact the user associated with the job application. 


```
DELETE /jobapps/:jobapp_id
```



## Request


### Path Parameters


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>jobapp_id
   </td>
   <td>ID of the jobapp
   </td>
  </tr>
</table>



### Request Body

None


## Response

No body


### Response Body Format

Success: No body 

Failure: JSON


### Response Statuses


<table>
  <tr>
   <td><strong>Outcome</strong>
   </td>
   <td><strong>Status Code</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Success
   </td>
   <td>204 No Content
   </td>
   <td>Job application deleted
   </td>
  </tr>
  <tr>
   <td>Failure
   </td>
   <td>404 Not Found
   </td>
   <td>Jobapp_id does not exist 
   </td>
  </tr>
</table>



### Response Examples


#### Success


```
Status: 204 No Content
```



#### Failure


```
Status: 404 Not Found

{
   "error": "jobapp_id does not exist"
}

```



# Modify a JobApp

Modify a job application. Using put, requires all fields to be sent in the body even if only one field being updated. 


```
PUT /jobapps/:jobapp_id
```



## Request


### Path Parameters


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td>jobapp_id
   </td>
   <td>ID of the jobapp
   </td>
  </tr>
</table>



### Request Body

Required


### Request Body Format

JSON


### Request JSON Attributes


<table>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>Description</strong>
   </td>
   <td><strong>Required?</strong>
   </td>
  </tr>
  <tr>
   <td>user_id
   </td>
   <td>ID of the User (align with user_id in the users data model)
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td>company
   </td>
   <td>Name of the company where submitting a job application
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td>role
   </td>
   <td>Position/role being applied to 
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td>application_date
   </td>
   <td>Date of submitting the job application
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td>location
   </td>
   <td>Location of job opportunity 
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td>description
   </td>
   <td>Description of the role
   </td>
   <td>Yes
   </td>
  </tr>
</table>



### Request Body Example


```
{
   "user_id": "61789280c0eca175a94eceaa",
   "company": "Audi",
   "role": "Engineer",
   "application_date": "11/2/2020",
   "location": "Salt Lake City, Utah",
   "description": "nice role"
}

```



## Response


### Response Body Format

JSON


### Response Statuses


<table>
  <tr>
   <td><strong>Outcome</strong>
   </td>
   <td><strong>Status Code</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>Success
   </td>
   <td>201
   </td>
   <td>Prints the updated jobapp 
   </td>
  </tr>
  <tr>
   <td>Failure
   </td>
   <td>400 
   </td>
   <td>Data not formatted properly
   </td>
  </tr>
  <tr>
   <td>Failure
   </td>
   <td>404 Not Found
   </td>
   <td>Jobapp_id not found 
   </td>
  </tr>
</table>



### Response Examples


#### Success


```
Status: 201

{
   "_id": "617895eec0eca175a94eceb3",
   "user_id": "61789280c0eca175a94eceaa",
   "company": "Audi",
   "role": "Engineer",
   "application_date": "11/2/2020",
   "location": "Salt Lake City, Utah",
   "description": "nice role",
   "__v": 0
}
```



#### Failure


```
Status: 400 
{
   "error": "Data not formatted properly"
}
}
```



```
Status: 404 Not Found

{
   "error": "jobapp_id does not exist"
}

```

