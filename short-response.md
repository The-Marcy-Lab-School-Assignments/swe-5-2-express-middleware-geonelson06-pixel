# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:

Express wraps node:http by providing a simpler layer on top of Node’s core HTTP module. With node:http, I would need to manually create a server, check req.method and req.url, parse the URL, and send responses inside conditional statements. In Express, we can simply define a route like app.get('/api/users', controller) and Express handles routing and request parsing automatically. It also provides helpful properties like req.params and req.query, which would otherwise need to be written manually.

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:

Controllers are functions that handle the logic for an endpoint and send a response back to the client. Middleware functions run during the request-response cycle and can log information, modify the request or response, or pass control to the next function using next(). Middleware typically runs before controllers and prepares the request. The controller then processes the request and returns the final response.

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:

Query strings and route parameters both allow data to be sent to the server through the URL. Route parameters are part of the path, such as /api/quotes/:id, and are used to access a specific resource. Query strings appear after ?, like /api/quotes?topic=science, and are usually used for filtering or modifying results. Route parameters are required parts of a route, while query strings are optional.

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:

Using a relative path like /api/quotes sends a request to the same origin that served the webpage. A full URL like https://dog.ceo/api/breeds/image/random sends a request to a different origin and may involve CORS rules. We avoid using http://localhost:8080/api/quotes because hardcoding the URL would break when the app is deployed. Relative paths work both locally and in production.