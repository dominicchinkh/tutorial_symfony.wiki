In modern web development, the way your application communicates with the server is just as important as the code itself. When building a Symfony application, adhering to [REST (Representational State Transfer)](https://en.wikipedia.org/wiki/REST) principles makes your app more predictable, organized, and scalable. 

The core of this architecture lies in HTTP Verbs. While HTML forms natively only support GET and POST, Symfony allows us to "spoof" other methods to create a truly RESTful system. Here is why and when you should use each.

## HTTP methods
### GET: The "Read-Only" request
The Purpose: Retrieval.

When you use GET, you are telling the server: "Give me information, but don't change anything".
* Why: GET requests are idempotent, meaning you can hit "Refresh" a thousand times and nothing on the server will change. Because the form data is appended to the URL (e.g., /search?q=symfony), users can bookmark the results or share the link with others.
* Safety: 
  * Never use GET for sensitive data like passwords or credit card numbers. Because GET data is appended to the URL (query strings), it remains visible in the browser history, [ISP](https://en.wikipedia.org/wiki/Internet_service_provider) logs, and server access logs.
  * Safety ([IDOR](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/IDOR) & Authorization): Avoid exposing raw, guessable user IDs in a route (e.g., `/user/profile/552`). If a user can simply change the ID in the URL to 553 and see someone else’s data, your app is vulnerable to an [IDOR](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/IDOR) attack.

### POST: The "Creator"
The Purpose: Creation.

POST is used to send data to the server to create a new resource.
* Why: Unlike GET, POST carries its data in the "request body." It has no size limits and the data is hidden from the URL.
* The [Redirect-After-Post Pattern](https://en.wikipedia.org/wiki/Post/Redirect/Get): In Symfony, after a successful POST, you should always redirect the user. This prevents the browser from asking "Do you want to resubmit this form?" if the user refreshes the page.

### PUT: The "Full Replacement"
The Purpose: Updating/Replacing an existing resource.

Technically, PUT is used when you want to replace a specific resource entirely with new data.
* Why: It is logically distinct from POST. In a RESTful Symfony controller, using PUT for updates keeps your routes clean
  * `POST /cars (Create a car)`
  * `PUT /cars/15 (Update car #15)`
* The "Spoofing" Trick: Since browsers can't send PUT via HTML forms, Symfony looks for a hidden _method field. If it sees `<input type="hidden" name="_method" value="PUT">`, it reroutes the request to your PUT controller action.

### DELETE: The "Remover"
The Purpose: Destruction.

As the name suggests, this method is used to remove a resource from the database.
* Why: Using DELETE instead of a standard POST (or heaven forbid, a GET link) provides a layer of intent and security. It ensures that a resource cannot be deleted by a search engine crawler accidentally clicking a link or a user simply navigating to a URL.
* Security: Like PUT, this requires method spoofing in Symfony.

## How Symfony implements Method Spoofing for PUT
If you’ve ever tried to build a truly RESTful web application, you’ve likely hit a frustrating wall: Standard HTML forms do not support PUT, PATCH, or DELETE. By default, browsers only understand GET and POST.

In a Symfony application, however, we can bypass this limitation using a technique called Method Spoofing.

### The problem: The HTML limitation
The HTML5 specification restricts the method attribute of the <form> tag to only two values. If you try to write <form method="PUT">, the browser will simply default to GET or fail silently. This makes it difficult to follow REST conventions where POST is for creating and PUT is for updating.

### The solution: Method Spoofing
Symfony provides a method spoofing strategy. You send a standard POST request, but you include a hidden instruction that tells Symfony: "I know the browser sent a POST, but please treat this request as a PUT."

1. The Twig Implementation
To trigger a PUT request in Symfony, your form must meet two criteria:

The actual form method must be POST.

You must include a hidden input named _method with the value PUT.

```Twig
<form action="/http-method" method="POST">
    <input type="hidden" name="_method" value="PUT">
    <button type="submit">Update Resource (PUT)</button>
</form>
```

2. The Controller Logic
Because Symfony intercepts the request and overrides the method, your controller can use the strict PUT requirement in its routing attribute.

```PHP
#[Route('/http-method', methods: ['PUT'])]
public function edit(): Response
{
    // Symfony successfully matched the 'PUT' method 
    // even though the browser sent a POST.
    return new Response('<html><body>PUT Method Handled</body></html>');
}
```

3. The configuration
The configuration setting `http_method_override: true` is the master switch that tells Symfony to trust and look for the `_method` parameter in a request.

* The very first thing Symfony checks is whether an override is even allowed or necessary. Overrides only happen if the actual request sent by the browser is a POST. You cannot override a GET request

* If `allowedHttpMethodOverride` is false, Symfony ignores all override attempts and treats the request as a standard POST. 

* If the guard clause passes, Symfony looks for the `_method` parameter, but only if you have explicitly enabled it.

```YAML
# config/packages/framework.yaml
framework:
    http_method_override: true
```

### How it works under the hood
If you look at the source code of `symfony/http-foundation/Request.php`, you’ll find the secret sauce behind RESTful forms in Symfony. Symfony’s `getMethod()` logic allows the framework to override the reality of the HTTP request to support PUT, PATCH, and DELETE.

1. The very first thing Symfony checks is whether an override is even allowed or necessary. Overrides only happen if the actual request sent by the browser is a POST. 

2. If `allowedHttpMethodOverride` is false, Symfony ignores all override attempts and treats the request as a standard POST.

3. Symfony looks for the `_method` parameter, but only if you have explicitly enabled it by setting `httpMethodParameterOverride` to true.

4. It looks in the request (POST data) first, then falls back to the query (URL parameters)

```PHP
// symfony/http-foundation/Request.php

/**
  * Gets the request "intended" method.
  *
  * If the X-HTTP-Method-Override header is set, and if the method is a POST,
  * then it is used to determine the "real" intended HTTP method.
  *
  * The _method request parameter can also be used to determine the HTTP method,
  * but only if enableHttpMethodParameterOverride() has been called.
  *
  * The method is always an uppercased string.
  *
  * @see getRealMethod()
  */
public function getMethod(): string
{
    ...
    if ('POST' !== $this->method || !(self::$allowedHttpMethodOverride ?? true)) {
        return $this->method;
    }

    ...
    if (!$method && self::$httpMethodParameterOverride) {
        $method = $this->request->get('_method', $this->query->get('_method', 'POST'));
    }
}
```

## Conclusion
By using the correct HTTP verbs, you transform your Symfony app from a collection of "scripts" into a professional API-driven architecture. It makes your routing files (`routes.yaml` or Attributes) self-documenting: anyone looking at your code will immediately know exactly what each URL is designed to do just by looking at the method.
