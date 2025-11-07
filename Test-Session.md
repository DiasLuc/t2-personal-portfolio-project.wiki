Session Report

Inspired by John Bach’s article on Session-Based Test Management (2001)

| Start Date and Time       | Tester     | Module                 |
| ------------------------- | ---------- | ---------------------- |
| November 7,  2025 1:20 PM | Lucas Dias | books/{bookId}/reviews |

Test Charter:

Explore the books/{bookId}/reviews endpoint of the book review API.

With the VADER Heuristic, focusing on the Data aspect since there’s a bug in US05-B with an empty list being returned when it should return an error.

In order to discover  if the API can handle unexpected and invalid inputs correctly, according to the business rules.

Tamanho da Sessão:15 minutos

Notes*:

(I) Swagger validates data to not allow strings or non-integer numbers in GET /books/{bookId}/reviews, while Postman returns error with “Invalid book ID” when passing in string, but returns empty list when passing in floating point number

(I) Both Swagger and Postman accept negative integer and return empty list at GET /books/{bookId}/reviews


(*) (I)nfo or (R)isks..

Defects::

US06-* - POST /books/{bookId}/reviews allows posting of review to a nonexistent bookId

US06-** - POST /books/{bookId}/reviews returns 201 instead of error when sending string as bookId through Postman, and returns object (indicating review was created) with bookId as null

Questions:

Does the second defect above actually add the review to the database? Not able to verify with Postman or Swagger, and don’t have an actual database in this case since everything is stored in memory.

