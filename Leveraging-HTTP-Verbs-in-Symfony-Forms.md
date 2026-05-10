In modern web development, the way your application communicates with the server is just as important as the code itself. When building a Symfony application, adhering to [REST (Representational State Transfer)](https://en.wikipedia.org/wiki/REST) principles makes your app more predictable, organized, and scalable. 

The core of this architecture lies in HTTP Verbs. While HTML forms natively only support GET and POST, Symfony allows us to "spoof" other methods to create a truly RESTful system. Here is why and when you should use each.

## GET: The "Read-Only" Request
The Purpose: Retrieval.

When you use GET, you are telling the server: "Give me information, but don't change anything".
* Why: GET requests are idempotent, meaning you can hit "Refresh" a thousand times and nothing on the server will change. Because the form data is appended to the URL (e.g., /search?q=symfony), users can bookmark the results or share the link with others.
* Safety: 
  * Never use GET for sensitive data like passwords or credit card numbers. Because GET data is appended to the URL (query strings), it remains visible in the browser history, [ISP](https://en.wikipedia.org/wiki/Internet_service_provider) logs, and server access logs.
  * Safety ([IDOR](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/IDOR) & Authorization): Avoid exposing raw, guessable user IDs in a route (e.g., `/user/profile/552`). If a user can simply change the ID in the URL to 553 and see someone else’s data, your app is vulnerable to an [IDOR](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/IDOR) attack.

## POST: The "Creator"
The Purpose: Creation.

POST is used to send data to the server to create a new resource.
* Why: Unlike GET, POST carries its data in the "request body." It has no size limits and the data is hidden from the URL.
* The [Redirect-After-Post Pattern](https://en.wikipedia.org/wiki/Post/Redirect/Get): In Symfony, after a successful POST, you should always redirect the user. This prevents the browser from asking "Do you want to resubmit this form?" if the user refreshes the page.

## PUT: The "Full Replacement" (Edit)
The Purpose: Updating/Replacing an existing resource.

Technically, PUT is used when you want to replace a specific resource entirely with new data.
* Why: It is logically distinct from POST. In a RESTful Symfony controller, using PUT for updates keeps your routes clean
  * `POST /cars (Create a car)`
  * `PUT /cars/15 (Update car #15)`
* The "Spoofing" Trick: Since browsers can't send PUT via HTML forms, Symfony looks for a hidden _method field. If it sees `<input type="hidden" name="_method" value="PUT">`, it reroutes the request to your PUT controller action.

## DELETE: The "Remover"
The Purpose: Destruction.

As the name suggests, this method is used to remove a resource from the database.
* Why: Using DELETE instead of a standard POST (or heaven forbid, a GET link) provides a layer of intent and security. It ensures that a resource cannot be deleted by a search engine crawler accidentally clicking a link or a user simply navigating to a URL.
* Security: Like PUT, this requires method spoofing in Symfony.

## POST, PUT, and DELETE: Why they MUST have CSRF
These are "unsafe" methods because they change data. Without CSRF protection, a malicious website can "forge" a request from a user's browser to your app.

* How the attack works: If a user is logged into BankApp.com and then visits EvilSite.com, the evil site can contain a hidden form that submits a POST to [BankApp.com/transfer-funds](https://BankApp.com/transfer-funds). Because the user's browser automatically sends their session cookies, the bank thinks the user intended to send that money.

* How the Token stops it: Symfony [generates a unique, unpredictable string (the CSRF token)](https://symfony.com/doc/current/security/csrf.html) that must be submitted with the form. EvilSite.com cannot "guess" or "read" this token from the user's session, so the forged request will be rejected by Symfony as invalid.

## Conclusion
By using the correct HTTP verbs, you transform your Symfony app from a collection of "scripts" into a professional API-driven architecture. It makes your routing files (`routes.yaml` or Attributes) self-documenting: anyone looking at your code will immediately know exactly what each URL is designed to do just by looking at the method.
