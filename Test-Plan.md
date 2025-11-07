**Adapted Test Plan and Strategy**

Based on ISO-29119-3. Leadership in Software Testing Course by Julio de Lima

**1. Epic and General Estimate of Testing Effort**

API for Book Ratings and Reviews app.

**2. User Stories and Estimate of Testing Effort**

| Code | Description | Effort |
| --- | --- | --- |
| US01 | As a user, I want to register with a username and password, so that I can create an account | Medium |
| US02 | As a registered user, I want to login with my credentials so that I can perform actions requiring authentication. | Medium |
| US03 | As a user, I want to view a list of all books, regardless of whether I’m logged in, so that I can see all available books without being logged in. | Low |
| US04 | As an authenticated user, I want to add a new book with title and author, so that book will be available for rating and reviewing | High |
| US05 | As a user, I want to view all of the reviews for a specific book, so that I can see what other people thought about the book | Low |
| US06 | As an authenticated user, I want to add a rating(1-10) and a review to a book, so that I can share my opinion | High |
| US07 | As an authenticated user, I want to delete my own review, so that I can remove my public feedback if I change my mind | High |

**3. Test Conditions and Layers**

**US01: Register a new user**

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| A | Unique Username;  Password provided | Status Code 201; Registration Success Object returned with: id, username | API |
| B | No Username; Password Provided | Status Code 400; Registration Failure ​​”Username and password required” | API |
| C | Unique Username; No Password Provided | Status Code 400; Registration Failure “Username and password required” | API |
| D | Existent Username; Password Provided | Status Code 409; Registration Failure “User already exists” | API |

**US02: Login and get JWT token**

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| A | Existing Username; Valid Password for Username | Status Code 200; Login Success JWT Token returned | API |
| B | Existing Username; Invalid Password | Status Code 401; Login Failure “Invalid Credentials” | API |
| C | No Username; Password Provided | Status Code 400; Login Failure “Username and password required” | API |
| D | Existing Username; No Password Provided | Status Code 400; Login Failure “Username and password required” | API |

**US03: List all books**

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| A | Request list of books | Status Code 200; List of books in database returned | API |

**US04: Add a new book**

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| A | User authenticated with valid token; Book Title passed in; Book Author passed in | Status Code 201; Book Add Success Book object returned with its: id, title, author “Book created” | API |
| B | User authenticated with valid token; No Book Title passed in; Book Author passed in | Status Code 400; Book Add Failure “Title and Author Required” | API |
| C | User authenticated with valid token; Book Title passed in; No Book Author passed in | Status Code 400; Book Add Failure “Title and Author Required” | API |
| D | No User Auth Token passed in; Book Title passed in; Book Author passed in | Status Code 401; Book Add Failure “Token required” | API |
| E | Invalid User Auth Token passed in; Book Title passed in; Book Author passed in | Status Code 403; Book Add Failure “Invalid token” | API |

**US05: Get reviews for a book**

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| A | Existing book ID | Status Code 200; Get Reviews Success List of review objects for book returned | API |
| B | Invalid book ID | Status Code 400; Get Review Failure “Invalid Book ID” | API |

**US06: Add a review for a book**

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| A | User authenticated with valid token; Valid Rating(1-10) passed in; Review text passed in | Status Code 201; Review Creation Success Review object returned with its: id, bookId, userId, username, rating, text. “Review created” | API |
| B | User authenticated with valid token; No Rating passed in; Review text passed in | Status Code 400; Review Creation Failure “Rating and text required or rating out of range” | API |
| C | User authenticated with valid token; Out of Range Rating passed in; Review text passed in | Status Code 400; Review Creation Failure “Rating and text required or rating out of range” | API |
| D | User authenticated with valid token; Valid Rating (1-10) passed in; No Review text passed in | Status Code 400; Review Creation Failure “Rating and text required or rating out of range” | API |
| E | No User Auth Token passed in; Valid Rating(1-10) passed in; Review text passed in | Status Code 401; Review Creation Failure “Token required” | API |
| F | Invalid User Auth Token passed in; Valid Rating(1-10) passed in; Review text passed in | Status Code 403; Review Creation Failure “Invalid Token” | API |

**US07: Delete a review**

| ID | Condition | Expected Result | Layer |
| --- | --- | --- | --- |
| A | User authenticated with valid token; Valid Review ID; Review Belongs to logged in user | Status Code 204; Review Deletion Success “Review deleted” | API |
| B | User authenticated with valid token; Valid Review ID; Review Belongs to OTHER user | Status Code 403; Review Deletion Failure “Invalid token or not authorized | API |
| C | No User Auth Token passed in; Valid Review ID; | Status Code 401; Review Deletion Failure “Token required” | API |
| D | Invalid Auth Token passed in; Valid Review ID; | Status Code 403; Review Deletion Failure “Invalid token” | API |
| E | User authenticated with valid token; Invalid Review ID; | Status Code 404; Review Deletion Failure “Review not found” | API |

**4. Exploratory Test Missions**

Explore the books/{bookId}/reviews endpoint of the book review API.

