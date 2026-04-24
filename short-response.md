# Short Response: Databases Checkpoint

Answer each question below in complete sentences. Aim for 3–5 sentences per answer — enough to show that you understand the concept, not just that you memorized a definition. Use the exact terms and concepts from the lessons, but write in your own words. Specific examples and analogies are encouraged.

---

## Question 1

What is the difference between **authentication** and **authorization**? Give a concrete example of how a user would encounter each in the context of a fullstack web application.

**Your answer:**

--- **Authentication** is for verifying the identity of a user. **Authorization** is for verifying that user has access to certain capabilities in an application. An example of Authentication would be signing into instagram and verifying that you are the user by logging in with the assigned password to that account. An example of authorization would be deleting a comment on that users instagram post, only the authorized account holder can delete comments from their post, a follower of that user cannot because they are not authorized to do so.

## Question 2

Why should passwords **never** be stored as plaintext in a database? Explain what hashing is and its key properties that allow a server to verify a password without ever storing the original?

**Your answer:**

--- ***Passwords*** should never be stored in plaintext because during the event of a data breach hackers can easily read the plaintext password. Not only will they have access to that account but its possible that the password might be reused for other important accounts and the hacker now has the passwords to those accounts as well. To solve this we use **hashing** hashing is the process of a computer generating an irreversible string from the original string(your password) this is a key property of hashing, preventing hackers from being able to decrypt the hashed password. Another important property for hashing a password would be pure, meaning that the same input always produces the same output.

## Question 3

Explain what it means when we say that "HTTP is stateless"? Explain why cookies are necessary in order to keep users logged-in across multiple sessions and how a server and a client work together to achieve this functionality.

**Your answer:**

--- When an ***HTTP is stateless*** it means there is no history of that request once it has been processed and completed. To solve this we use cookies, cookies is a small piece of data given to the browser by the server that is used during every request to the domain. The data is always a unique id that we use to identify each session in the browser. Being that http's are stateless, we use cookies so that the server can remember who we are. First you send your credentials to the server, then the server verifies your identity and creates a session ID in the database. The browsers sees that header and locally stores that piece of data. Now everytime you make a request the site, the browser automatically attaches the cookies to the request, the server then looks at the ID, checks the database for verification of the user and then sends your private data without having to use your username and password.

## Question 4

A frontend can hide a "Delete Account" button from users who aren't logged in. Why isn't that enough to protect the `DELETE /api/users/:id` route on the server? What are the two layers of protection that the backend implements to protect against this?

**Your answer:**

--- Hiding a button only affects the user interface, but an attacker can still bypass the UI and send a direct network request to your endpoint using tools like Postman or CURL. To prevent unauthorized actions, the backend must implement these two layers: 
Authentication, which verifies the user's identity to ensure they are who they say they are.
Authorization, which checks permissions to ensure the verified user actually has the right to delete that specific account.

## Question 5

What is **SQL injection**? Explain what makes the code below unsafe, then describe how parameterized queries fix the problem.

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

--- ***SQL injection*** is a vulnerability where an attacker inserts malicious code into an input field to manipulate a database query. The provided code is unsafe because it uses string interpolation, allowing an attacker to bypass authentication or view private data. ***Parameterized queries*** fix this by using placeholders (like $1 or ?) to treat user input as data instead of executable code. This ensures the database engine never translates the input as part of the SQL command itself.

## Question 6

What problem does the **`/api/auth/me`** endpoint pattern solve? When does the frontend call it and what does it return?

**Your answer:**

--- The endpoint solves the problem of the frontend forgetting who the user is whenever the browser is refreshed. Because frontend state is cleared on refresh, this endpoint allows the application to re-sync with the server's session. The frontend calls it immediately when the app loads or a user returns to the site, and the server returns the authenticated user's profile data if a valid session cookie is present.
