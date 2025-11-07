**Adapted Test Plan**

**and Strategy**

Based on ISO-29119-3. **Leadership in Software Testing Course** by
[[Júlio de Lima]{.underline}](http://www.juliodelima.com.br)

**1. Epic and General Estimate of Testing Effort**

API for Book Ratings and Reviews app.

**2. User Stories and Estimate of Testing Effort**

  -----------------------------------------------------------------------
  Code        Description                                  Effort
  ----------- -------------------------------------------- --------------
  US01        As a user, I want to register with a         Medium
              username and password, so that I can create  
              an account                                   

  US02        As a registered user, I want to login with   Medium
              my credentials so that I can perform actions 
              requiring authentication.                    

  US03        As a user, I want to view a list of all      Low
              books, regardless of whether I'm logged in,  
              so that I can see all available books        
              without being logged in.                     

  US04        As an authenticated user, I want to add a    High
              new book with title and author, so that book 
              will be available for rating and reviewing   

  US05        As a user, I want to view all of the reviews Low
              for a specific book, so that I can see what  
              other people thought about the book          

  US06        As an authenticated user, I want to add a    High
              rating(1-10) and a review to a book, so that 
              I can share my opinion                       

  US07        As an authenticated user, I want to delete   High
              my own review, so that I can remove my       
              public feedback if I change my mind          
  -----------------------------------------------------------------------

**3. Test Conditions and Layers**

**US01: Register a new user**

+-----+----------------------------+--------------------+-------------+
| ID  | Condition                  | Expected Result    | Layer       |
+=====+============================+====================+=============+
| A   | Unique Username;           | Status Code 201;   | API         |
|     |                            |                    |             |
|     | Password provided          | Registration       |             |
|     |                            | Success            |             |
|     |                            |                    |             |
|     |                            | Object returned    |             |
|     |                            | with: id, username |             |
+-----+----------------------------+--------------------+-------------+
| B   | No Username;               | Status Code 400;   | API         |
|     |                            |                    |             |
|     | Password Provided          | Registration       |             |
|     |                            | Failure            |             |
|     |                            |                    |             |
|     |                            | ​​"Username and      |             |
|     |                            | password required" |             |
+-----+----------------------------+--------------------+-------------+
| C   | Unique Username;           | Status Code 400;   | API         |
|     |                            |                    |             |
|     | No Password Provided       | Registration       |             |
|     |                            | Failure            |             |
|     |                            |                    |             |
|     |                            | "Username and      |             |
|     |                            | password required" |             |
+-----+----------------------------+--------------------+-------------+
| D   | Existent Username;         | Status Code 409;   | API         |
|     |                            |                    |             |
|     | Password Provided          | Registration       |             |
|     |                            | Failure            |             |
|     |                            |                    |             |
|     |                            | "User already      |             |
|     |                            | exists"            |             |
+-----+----------------------------+--------------------+-------------+

**US02: Login and get JWT token**

+-----+----------------------------+-----------------+----------------+
| ID  | Condition                  | Expected Result | Layer          |
+=====+============================+=================+================+
| A   | Existing Username;         | Status Code     | API            |
|     |                            | 200;            |                |
|     | Valid Password for         |                 |                |
|     | Username                   | Login Success   |                |
|     |                            |                 |                |
|     |                            | JWT Token       |                |
|     |                            | returned        |                |
+-----+----------------------------+-----------------+----------------+
| B   | Existing Username;         | Status Code     | API            |
|     |                            | 401;            |                |
|     | Invalid Password           |                 |                |
|     |                            | Login Failure   |                |
|     |                            |                 |                |
|     |                            | "Invalid        |                |
|     |                            | Credentials"    |                |
+-----+----------------------------+-----------------+----------------+
| C   | No Username;               | Status Code     | API            |
|     |                            | 400;            |                |
|     | Password Provided          |                 |                |
|     |                            | Login Failure   |                |
|     |                            |                 |                |
|     |                            | "Username and   |                |
|     |                            | password        |                |
|     |                            | required"       |                |
+-----+----------------------------+-----------------+----------------+
| D   | Existing Username;         | Status Code     | API            |
|     |                            | 400;            |                |
|     | No Password Provided       |                 |                |
|     |                            | Login Failure   |                |
|     |                            |                 |                |
|     |                            | "Username and   |                |
|     |                            | password        |                |
|     |                            | required"       |                |
+-----+----------------------------+-----------------+----------------+

**US03: List all books**

+-----+----------------------------+-----------------+----------------+
| ID  | Condition                  | Expected Result | Layer          |
+=====+============================+=================+================+
| A   | Request list of books      | Status Code     | API            |
|     |                            | 200;            |                |
|     |                            |                 |                |
|     |                            | List of books   |                |
|     |                            | in database     |                |
|     |                            | returned        |                |
+-----+----------------------------+-----------------+----------------+

**US04: Add a new book**

+-----+----------------------------+-----------------+----------------+
| ID  | Condition                  | Expected Result | Layer          |
+=====+============================+=================+================+
| A   | User authenticated with    | Status Code     | API            |
|     | valid token;               | 201;            |                |
|     |                            |                 |                |
|     | Book Title passed in;      | Book Add        |                |
|     |                            | Success         |                |
|     | Book Author passed in      |                 |                |
|     |                            | Book object     |                |
|     |                            | returned with   |                |
|     |                            | its: id, title, |                |
|     |                            | author          |                |
|     |                            |                 |                |
|     |                            | "Book created"  |                |
+-----+----------------------------+-----------------+----------------+
| B   | User authenticated with    | Status Code     | API            |
|     | valid token;               | 400;            |                |
|     |                            |                 |                |
|     | No Book Title passed in;   | Book Add        |                |
|     |                            | Failure         |                |
|     | Book Author passed in      |                 |                |
|     |                            | "Title and      |                |
|     |                            | Author          |                |
|     |                            | Required"       |                |
+-----+----------------------------+-----------------+----------------+
| C   | User authenticated with    | Status Code     | API            |
|     | valid token;               | 400;            |                |
|     |                            |                 |                |
|     | Book Title passed in;      | Book Add        |                |
|     |                            | Failure         |                |
|     | No Book Author passed in   |                 |                |
|     |                            | "Title and      |                |
|     |                            | Author          |                |
|     |                            | Required"       |                |
+-----+----------------------------+-----------------+----------------+
| D   | No User Auth Token passed  | Status Code     | API            |
|     | in;                        | 401;            |                |
|     |                            |                 |                |
|     | Book Title passed in;      | Book Add        |                |
|     |                            | Failure         |                |
|     | Book Author passed in      |                 |                |
|     |                            | "Token          |                |
|     |                            | required"       |                |
+-----+----------------------------+-----------------+----------------+
| E   | Invalid User Auth Token    | Status Code     | API            |
|     | passed in;                 | 403;            |                |
|     |                            |                 |                |
|     | Book Title passed in;      | Book Add        |                |
|     |                            | Failure         |                |
|     | Book Author passed in      |                 |                |
|     |                            | "Invalid token" |                |
+-----+----------------------------+-----------------+----------------+

**US05: Get reviews for a book**

+-----+----------------------------+------------------+---------------+
| ID  | Condition                  | Expected Result  | Layer         |
+=====+============================+==================+===============+
| A   | Existing book ID           | Status Code 200; | API           |
|     |                            |                  |               |
|     |                            | Get Reviews      |               |
|     |                            | Success          |               |
|     |                            |                  |               |
|     |                            | List of review   |               |
|     |                            | objects for book |               |
|     |                            | returned         |               |
+-----+----------------------------+------------------+---------------+
| B   | Invalid book ID            | Status Code 400; | API           |
|     |                            |                  |               |
|     |                            | Get Review       |               |
|     |                            | Failure          |               |
|     |                            |                  |               |
|     |                            | "Invalid Book    |               |
|     |                            | ID"              |               |
+-----+----------------------------+------------------+---------------+

**US06: Add a review for a book**

+-----+----------------------------+---------------------+-----------+
| ID  | Condition                  | Expected Result     | Layer     |
+=====+============================+=====================+===========+
| A   | User authenticated with    | Status Code 201;    | API       |
|     | valid token;               |                     |           |
|     |                            | Review Creation     |           |
|     | Valid Rating(1-10) passed  | Success             |           |
|     | in;                        |                     |           |
|     |                            | Review object       |           |
|     | Review text passed in      | returned with its:  |           |
|     |                            | id, bookId, userId, |           |
|     |                            | username, rating,   |           |
|     |                            | text.               |           |
|     |                            |                     |           |
|     |                            | "Review created"    |           |
+-----+----------------------------+---------------------+-----------+
| B   | User authenticated with    | Status Code 400;    | API       |
|     | valid token;               |                     |           |
|     |                            | Review Creation     |           |
|     | No Rating passed in;       | Failure             |           |
|     |                            |                     |           |
|     | Review text passed in      | "Rating and text    |           |
|     |                            | required or rating  |           |
|     |                            | out of range"       |           |
+-----+----------------------------+---------------------+-----------+
| C   | User authenticated with    | Status Code 400;    | API       |
|     | valid token;               |                     |           |
|     |                            | Review Creation     |           |
|     | Out of Range Rating passed | Failure             |           |
|     | in;                        |                     |           |
|     |                            | "Rating and text    |           |
|     | Review text passed in      | required or rating  |           |
|     |                            | out of range"       |           |
+-----+----------------------------+---------------------+-----------+
| D   | User authenticated with    | Status Code 400;    | API       |
|     | valid token;               |                     |           |
|     |                            | Review Creation     |           |
|     | Valid Rating (1-10) passed | Failure             |           |
|     | in;                        |                     |           |
|     |                            | "Rating and text    |           |
|     | No Review text passed in   | required or rating  |           |
|     |                            | out of range"       |           |
+-----+----------------------------+---------------------+-----------+
| E   | No User Auth Token passed  | Status Code 401;    | API       |
|     | in;                        |                     |           |
|     |                            | Review Creation     |           |
|     | Valid Rating(1-10) passed  | Failure             |           |
|     | in;                        |                     |           |
|     |                            | "Token required"    |           |
|     | Review text passed in      |                     |           |
+-----+----------------------------+---------------------+-----------+
| F   | Invalid User Auth Token    | Status Code 403;    | API       |
|     | passed in;                 |                     |           |
|     |                            | Review Creation     |           |
|     | Valid Rating(1-10) passed  | Failure             |           |
|     | in;                        |                     |           |
|     |                            | "Invalid Token"     |           |
|     | Review text passed in      |                     |           |
+-----+----------------------------+---------------------+-----------+

**US07: Delete a review**

+-----+----------------------------+-----------------+----------------+
| ID  | Condition                  | Expected Result | Layer          |
+=====+============================+=================+================+
| A   | User authenticated with    | Status Code     | API            |
|     | valid token;               | 204;            |                |
|     |                            |                 |                |
|     | Valid Review ID;           | Review Deletion |                |
|     |                            | Success         |                |
|     | Review Belongs to logged   |                 |                |
|     | in user                    | "Review         |                |
|     |                            | deleted"        |                |
+-----+----------------------------+-----------------+----------------+
| B   | User authenticated with    | Status Code     | API            |
|     | valid token;               | 403;            |                |
|     |                            |                 |                |
|     | Valid Review ID;           | Review Deletion |                |
|     |                            | Failure         |                |
|     | Review Belongs to OTHER    |                 |                |
|     | user                       | "Invalid token  |                |
|     |                            | or not          |                |
|     |                            | authorized      |                |
+-----+----------------------------+-----------------+----------------+
| C   | No User Auth Token passed  | Status Code     | API            |
|     | in;                        | 401;            |                |
|     |                            |                 |                |
|     | Valid Review ID;           | Review Deletion |                |
|     |                            | Failure         |                |
|     |                            |                 |                |
|     |                            | "Token          |                |
|     |                            | required"       |                |
+-----+----------------------------+-----------------+----------------+
| D   | Invalid Auth Token passed  | Status Code     | API            |
|     | in;                        | 403;            |                |
|     |                            |                 |                |
|     | Valid Review ID;           | Review Deletion |                |
|     |                            | Failure         |                |
|     |                            |                 |                |
|     |                            | "Invalid token" |                |
+-----+----------------------------+-----------------+----------------+
| E   | User authenticated with    | Status Code     | API            |
|     | valid token;               | 404;            |                |
|     |                            |                 |                |
|     | Invalid Review ID;         | Review Deletion |                |
|     |                            | Failure         |                |
|     |                            |                 |                |
|     |                            | "Review not     |                |
|     |                            | found"          |                |
+-----+----------------------------+-----------------+----------------+

**4. Exploratory Test Missions**

> Explore the books/{bookId}/reviews endpoint of the book review API.
