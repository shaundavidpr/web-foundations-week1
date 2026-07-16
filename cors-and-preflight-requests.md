# CORS & Preflight Requests – Concept + Practical Investigation
## Part 1 – Concept Understanding
### 1. What CORS is and why it exists?
----
- CORS (Cross-Origin Resource Sharing) controls whether a web page running on one origin can make requests to a server on a different origin.
- If you're on site A and its javascript tries to fetch data from site B, the browser stops it. This is called the same-origin policy.
- It exists so that a malicious website can't secretly use your logged-in session on another site to steal your data.
- CORS is like how a server says " it's fine, I trust requests from this other origin." It does this by sending back specific HTTP headers.
- If that header is present and matches, the browser lets the JavaScript read the response. If it's missing or doesn't match, the browser blocks it even though the server already sent the data over the network.
### 2. What is an Origin?
- An origin is the combination of three things from a URL - scheme, host and port.

```scheme://host:port ```

- Two URLs are the same origin only if all three match exactly.
The origin is the unit the browser uses to decide "is this the same site or not.
- When your browser sends a cross-origin request, it includes an origin header so the server knows who's asking.
#### Same-origin vs Cross-origin
----
Reference URL: `https://example.com:443/page1`
| Compared URL | Same or Cross-origin? | Reason |
|---|---|---|
| `https://example.com/page2` | Same-origin | Same scheme, host, and port path is irrelevant |
| `https://Example.com/anything` | Same-origin | Host comparison is not case sensitive |
| `http://example.com` | Cross-origin | Different scheme |
| `https://example.com:8080` | Cross-origin | Different port |
| `https://api.example.com` | Cross-origin | Different,host subdomains count as separate origins |
| `https://example.org` | Cross-origin | Different host |

### 3. What is a Cross-Origin Request?
- A cross-origin request is any HTTP request made by JavaScript running on one origin, targeting a different origin.
- If a script running on `https://app.example.com` callS `https://api.example.com`, that's a cross-origin request.
- A request counts as cross-origin when any one of the three scheme,host or port differs between the page making the request and the URL being requested.
- If all three match exactly, it's same-origin and no cross-origin rules apply. If even one differs, the browser treats it as cross-origin — and that's when the same-origin policy kicks in, potentially blocking the response unless the server sends the right CORS headers.
### 4. Simple Requests vs Preflighted Requests
- Simple request: A basic cross-origin request the browser just sends right away, no questions asked. This applies to plain GET, HEAD, or POST requests that use only ordinary headers and a form-style Content-Type.
- Preflighted request: A cross-origin request the browser checks with the server first, before actually sending it. This happens whenever the request is riskier or less common like using PUT or DELETE, adding a custom header such as Authorization, or sending JSON. 
### 5. What is a Preflight OPTIONS Request?
- A preflight OPTIONS request is a small check-in request the browser automatically sends before a risky cross-origin request, to ask the server whether it's actually okay to go ahead. Its only job is to ask permission.
- The browser sends a preflight OPTIONS request whenever the actual request doesn't qualify as simple.
### 6. What Triggers a Preflight
- A preflight is triggered whenever a request steps outside the simple request boundaries.
- There are three main triggers:
     
     - Non simple HTTP methods
     - Custom headers
     - Non simple content type
### 7. Key CORS Response Headers:
- Access-Control-Allow-Origin
    
     - This tells the browser which origins are permitted to read the response. Without it the browser blocks the response from reaching the requesting JavaScript, even though the server already sent it.
- Access-Control-Request-Method
   
     - This header tells the browser which HTTP methods the server permits for cross-origin requests. It's the server's answer to the preflight's ``` Access-Control-Request-Method ``` header confirming whether the method the browser is about to use is actually allowed.
- Access-Control-Allow-Headers
     
     - This header tells the browser which request headers the server permits for cross-origin requests. It's the server's answer to the preflight's ` Access-Control-Request-Headers `header, confirming whether the custom headers the browser is about to send are actually allowed.
- Access-Control-Allow-Credentials (and rule against using * with credentials)
    
    - This header tells the browser whether the server allows credentials like cookies, HTTP authorization, or client-side TLS to be included in a cross-origin request. Without it, the browser strips credentials from cross-origin requests by default and won't expose the response to JavaScript if credentials were sent anyway.

### Why it works in Postman or curl but not in the browser ?
- You test an API in Postman, everything works fine, but the exact same request from a browser fails with a CORS error. The reason comes down to where CORS is enforced.
- CORS is not a server-side security feature, it's entirely a browser-side restriction. The browser is the one enforcing the same-origin policy on behalf of the user, and CORS headers are just the server's way of telling the browser "you're allowed".
- The process happening here:
    
     - The browser sends the request or a preflight, if needed.
      
    - The server processes it and sends back a response regardless of CORS headers, the server does its job either way.

    - The browser then checks the response headers against the origin of the page that made the request.

    - If the headers don't permit it, the browser throws away the response and blocks the JavaScript from ever seeing it even though the data already arrived over the network.
- Postman and curl are not because they are not browsers. They're standalone HTTP clients with no concept of origin, no same-origin policy, and no JavaScript execution context to protect. So there's nothing for CORS to protect against in the first place.

- Curl simply sends the request and prints whatever comes back. It doesn't inspect `Access-Control-Allow-Origin` or care whether it's present.
- Postman behaves the same way. It's built for testing and debugging APIs directly, not for simulating a web page's security context.

- Both will show you the full response even if the `Access-Control-Allow-Origin` header is missing or wrong, because CORS enforcement literally doesn't exist outside a browser's JavaScript environment.

## Practical Investigation
----
| Case | OPTIONS request seen? | Main request result | Console error message | Key request/response headers | Fix needed |
|---|---|---|----------|---|---|
| **1: Simple GET** |NO|201 Created|NONE |ACAC - true,  ACAO - null |NONE|
| **2: Simple POST (form-encoded)** |NO|201 Created |NONE |ACAC - true,  ACAO - null |NONE|
| **3: Non-simple POST (JSON)** |YES |Preflight: 204 No Content then main request: 201 Created204|NONE|ACAC - true,  ACAO - null  |NONE|
| **4: Preflight + credentials** |YES|Preflight: 204 No Content then main request: 201 Created| The value of the 'Access-Control-Allow-Origin' header in the response must not be the wildcard '*' when the request's credentials mode is 'include'| ACAC - true,  ACAO - *|You need to change ACAO from the wildcard * to the specific origin that's making the request |

## Part 2 – Real-World CORS Problem – Learning from a Developer
### A real-world CORS or API communication problem they faced.
- When I spoke to a dev, they came accross a CORS issue when connecting the frontend and backend.
- They found error through the console in the devtools.
- They solved it by instead of giving the * directly they gave the URL to the server so the browser can connect directly with the URL.
## Part 2 – Real-World CORS Problem – Learning from a Developer
### A real-world CORS or API communication problem they faced.
- When I spoke to a dev, they came accross a CORS issue when connecting the frontend and backend.
- They found error through the console in the devtools.
- They solved it by instead of giving the * directly they gave the URL to the server so the browser can connect directly with the URL.
