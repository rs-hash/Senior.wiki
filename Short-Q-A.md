## React
## Javascript
**1.common function to implement both sum(1,2) and sum(1)(2)**

```javascript
function sum(a, b) {
   if (b === undefined) {
      return function (b) {
         return a + b;
      }
      return a + b;
   }
}

```
**2. Currying - getSum(5)(4)(3)(2)(1)**

```javascript

const getSum = (a) => (b) => (c) => (d) => (e) => a + b + c + d + e

```

**3. Find output**

```javascript
typeof(5+"5"-5) = number

5 + "5" = "55"

"55" - 5 = 50

typeof(50) = number
```
 
**4. setTimeout & setInterval**

```javascript

function sayHi(phrase, who) {
  alert( phrase + ', ' + who );
}

setTimeout(sayHi, 1000, "Hello", "John"); // Hello, John
```

```javascript
let timerId = setTimeout(() => alert("never happens"), 1000);
alert(timerId); // timer identifier

clearTimeout(timerId);
alert(timerId); // timer identifier will print

```
```javascript
// repeat with the interval of 2 seconds
let timerId = setInterval(() => alert('tick'), 2000);

// after 5 seconds stop
setTimeout(() => { clearInterval(timerId); alert('stop'); }, 5000);
```
 Zero delay setTimeout
```javascript
setTimeout(() => alert("World"));

alert("Hello"); // Hello World
```

**5. HTTP Methods**

**GET - is used to request data from a specified resource.**

can be cached and bookmarked, should not be used for sensitive data or data that'll cause side effect

```javascript
fetch('api')
   .then(response => response.json())
   .then(data => console.log(data))
   .catch(err => console.error("error" + err))
```
**POST - is used to send data to a server to create/update a resource.**

sends data in the request body, used for sensitive data that cause side effects, on click of back button data will be re-submitted. POST is a little safer than GET because the parameters are not stored in browser history or in web server logs

```javascript
const postData = {
   username: 'example_name',
   password: 'example_password'
};

const postDataAsync = async () => {
   try {
      const response = await fetch('api', {
         method: 'POST',
         headers: {
            'Content-Type': 'application/json'
         },
         body: JSON.stringify(postData)
      })

      if (!response.ok) throw new Error('Failed to Fetch')

      const data = await response.json()
      console.log(data)
   } catch (error) {
      console.error('Error posting data:', error);
   }
}

```
**PUT - is used to send data to a server to create/update a resource.**

* The difference between POST and PUT is that PUT requests are idempotent. That is, calling the same PUT request multiple times will always produce the same result. In contrast, calling a POST request repeatedly have side effects of creating the same resource multiple times.
* Generally, when a PUT request creates a resource the server will respond with a 201 (Created), and if the request modifies existing resource the server will return a 200 (OK) or 204 (No Content).

**DELETE - deletes the specified resourced and Idempotent**

```javascript
const deleteUser = async () => {
   try {
      const response = await fetch('api/user/123', {
         method: 'DELETE'
      });
      if (response.ok) {
         console.log('deleted successfully')
      } else {
         console.error('Error deleting user')
      }
   } catch (error) {}
}
```

**PATCH - similar to POST and PUT & only apply partial modifications to the resource**

* A PATCH request is one of the lesser-known HTTP methods, but it is similar to POST and PUT. 
* The difference with PATCH is that you only apply partial modifications to the resource. 
* The difference between PATCH and PUT, is that a PATCH request is non-idempotent (like a POST request). 
* To expand on partial modification, say you’re API has a /users/{{userid}} endpoint, and a user has a username. 
* With a PATCH request, you may only need to send the updated username in the request body - as opposed to POST and PUT which require the full user entity.

```javascript
const someData = {
 completed: true // update that task is completed
}
const patchMethod = {
 method: 'PATCH', // Method itself
 headers: {
  'Content-type': 'application/json; charset=UTF-8' // Indicates the content 
 },
 body: JSON.stringify(someData) // We send data in JSON format
}

// make the HTTP patch request using fetch api
fetch(url, patchMethod)
  .then(response => response.json())
  .then(data => console.log(data)) // Manipulate the data retrieved back, if we want to do something with it
  .catch(err => console.log(err)) // Do something with the error
```

**HEAD - method is almost identical to GET, except without the response body.** 

* In other words, if GET /users returns a list of users, then HEAD /users will make the same request but won't get back the list of users.
* HEAD requests are useful for checking what a GET request will return before actually making a GET request. 
* For example, if a URL might produce a large download, a HEAD request could read its Content-Length header to check the filesize without actually downloading the file.

```javascript

HTTP/1.1 200 OK
Date: Mon, 23 Sept 2021 12:28:53 GMT
Server: Apache/2.2.14 (Win32)
Last-Modified: Wed, 22 Jul 2021 19:15:56 GMT
ETag: "34aa387-d-1568eb00"
Vary: Authorization,Accept
Accept-Ranges: bytes
Content-Length: 88
Content-Type: application/json
Connection: Closed

```


**OPTIONS - requests permitted communication options for a given URL or server.**


* A client can specify a URL with this method, or an asterisk (*) to refer to the entire server. The OPTIONS request should return data describing what other methods and operations the server supports at the given URL
* In CORS, a preflight request is sent with the OPTIONS method so that the server can respond if it is acceptable to send the request.

```javascript
OPTIONS * HTTP/1.1 
Host: medium.com 
Origin: https://medium.com/ 

And the server response:
HTTP/1.1 200 OK 
Allow: GET,POST,PUT,PATCH,DELETE,HEAD,OPTIONS 
Access-Control-Allow-Origin: https://medium.com/ 
Access-Control-Allow-Methods: GET,POST,PUT,PATCH,DELETE,HEAD,OPTIONS 
Access-Control-Allow-Headers: Content-Type
```

**TRACE The HTTP TRACE method is designed for diagnostic purposes.**

 It performs a message loop-back test along the path to the target resource, providing a useful debugging mechanism.

**6. HTTP Status codes**

1. 1xx informational
1. 2xx success
1. 3xx Redirection
1. 4xx Client Error
1. 5xx Server Error

* 100 ( Continue )
* 101 ( Switching Protocols )
* 200 (OK): Request Successful
* 201 (Created): New resource created.
* 204 (No Content)
* 300 (Multiple Choices)
* 301 (Moved Permanently)
* 302 (Found) Moved Temporarily 
* 304 (Not Modified)
* 400 (Bad Request)
* 401 (Unauthorized): ( requires user authentication ) I need you to identify yourself before I can finish this request. [Note: This is one of the more unfortunately named headers. It should really be titled Unauthenticated; 403 is more like Unauthorized.]
* 403 (Forbidden): You asked for something you're not allowed to have.
* 404 (Not Found): You asked for a resource, but there isn't one that matches your description.
* 500 (Server Error): Something went wrong, so I can't give you what you asked for right now. Sorry about that.
* 502 (Bad Gateway): I don't support that kind of request right now.
* 503 (Service Unavailable): I'm not able to respond to requests right now.
* 504 Gateway Timeout

**7. var, let, const**

* `var` is function-scoped and hoisted, `let` and `const` are block scoped and not hoisted as `var`
* `const` variables cannot be reassigned after initialization
* function declarations with `let`, `const` cannot be called before their declaration in code


1) var: 
   - function scoped ( visible throughout the entire function in which they are declared, regardless of block scope )
   - can be redeclared and reassigned
   - hoisted to the top of the containing function - available for use before declaration
   - can be called before actual declaration in the code
2) let:
   - block scoped - only accessible within the block in which they are declared
   - can be reassigned cannot be redeclared within the same scope
   - they are hoisted to the top of their block scope but they are not initialized until the actual declaration is encountered during runtime 
     known as temporal dead zone
3) const:
   - block scoped similar to let
   - cannot be reassigned or redeclared within the same scope
   - they must be initialized during declaration
   - if the value of const is Object or Array, elements can be modified but the variable cannot be reassigned

8. Hoisting 

Hoisting is a JavaScript mechanism where variables and function declarations are moved to the top of their containing scope during the compilation phase, before the code is executed. This means that regardless of where variables and function declarations are declared within their scope, they are treated as if they were declared at the top of the scope.

There are two main types of hoisting:

Variable Hoisting:

When variables declared with var are hoisted, only the variable declaration (not the initialization) is hoisted to the top of the scope.
This means that the variable is accessible (but undefined) from the start of the scope until the actual declaration is reached during runtime.
Example:
javascript
Copy code
console.log(x); // Output: undefined
var x = 10;
Function Hoisting:

Function declarations are hoisted in their entirety, including both the declaration and the function body.
This means that functions declared with function keyword can be called before their actual declaration in the code.
Example:
javascript
Copy code
example(); // This works
function example() {
    console.log('Function hoisting');
}
However, it's important to note that hoisting applies only to function declarations and variable declarations using var, not let or const. Variables declared with let or const are hoisted to the top of their block scope, but they are not initialized until the actual declaration is encountered during runtime. This is known as the "temporal dead zone" and can lead to ReferenceErrors if accessed before initialization.

