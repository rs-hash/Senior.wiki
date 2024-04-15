## General
### 1. Monolithic:

Refers to a traditional software architecture where an entire application is developed as a single, tightly coupled unit. This includes both frontend and backend components tightly integrated into one codebase.
Often associated with challenges such as scalability, maintenance complexity, and limited agility in introducing changes or updates.

### 2. Microfrontend:

An architectural pattern for frontend development where a large, monolithic frontend application is decomposed into smaller, more manageable frontend modules or micro frontends.
Each microfrontend is responsible for a specific feature or functionality, can be developed, tested, and deployed independently, and can be composed together to form a unified user interface.

### 3. Monorepo:

Refers to a version control repository that contains multiple projects, modules, or applications within a single repository.
All related codebases, dependencies, configurations, and version history are centralized in the monorepo, promoting code sharing, collaboration, and versioning across projects.

### 4. Multisite:

Describes an architectural approach where a single platform or infrastructure hosts and manages multiple independent websites or web applications.
Each site within the multisite architecture has its own configurations, content, users, and possibly different technologies or platforms, while sharing common resources and management tools.

### 5. Monolithic vs. Microfrontend:

Monolithic architectures are the opposite of microfrontend architectures. Monolithic applications are large, single-unit systems, while microfrontends decompose the frontend into smaller, independent modules.
Microfrontends aim to address the limitations of monolithic architectures by promoting modularity, independence, and agility in frontend development.

### 6. Monorepo vs. Multisite:

Monorepos can be used to manage codebases for both monolithic and microfrontend architectures. They facilitate code sharing, versioning, and collaboration across projects within a single repository.
Microsites and multisite architectures are related in the sense that multisite architectures can host multiple microsites, each operating independently but sharing common resources and management infrastructure.

### 7. CORS
* CORS stands for Cross-Origin Resource Sharing. It's a security feature implemented by web browsers to control which web applications running at one origin (domain, protocol, and port) have permission to access resources from another origin. An origin is defined as the combination of protocol, domain, and port, like https://example.com.

`Same-Origin Policy:`

* By default, web browsers enforce a Same-Origin Policy. This policy restricts web pages from making requests to a different origin (e.g., different domain, protocol, or port) for security reasons. This restriction prevents potential security vulnerabilities, such as cross-site scripting (XSS) attacks.

`Cross-Origin Requests:`

* CORS allows controlled access to resources from different origins. When a web page makes a cross-origin HTTP request (e.g., using JavaScript's fetch or XMLHttpRequest), the browser sends an HTTP request with an Origin header indicating the requesting origin.

`Preflight Requests:`

* For certain types of cross-origin requests (e.g., those with custom headers or methods like PUT or DELETE), the browser first sends a preflight request using the OPTIONS HTTP method to check if the server allows the actual request. This preflight request includes additional headers like Access-Control-Request-Method and Access-Control-Request-Headers.

`Server-Side Configuration:`

* The server receiving the cross-origin request can respond with appropriate CORS headers to indicate whether the request is allowed or denied. These headers include:
* `Access-Control-Allow-Origin`: Specifies which origins are allowed to access the resource. It can be set to a specific origin, "*", or a list of allowed origins.
* `Access-Control-Allow-Methods`: Specifies the HTTP methods (e.g., GET, POST, PUT) allowed for the resource.
* `Access-Control-Allow-Headers`: Specifies the HTTP headers allowed in the request.
* `Access-Control-Allow-Credentials`: Indicates if the request can include credentials (e.g., cookies, HTTP authentication).
* `Access-Control-Expose-Headers`: Specifies which headers can be exposed to the client.

`Handling CORS Errors:`

* If the browser detects a CORS violation (e.g., when the server doesn't include the necessary CORS headers), it blocks the request, and JavaScript code attempting to access the response data will receive a CORS error. This error can be handled in the frontend code to provide appropriate feedback to users or take corrective actions.

### 8. Performance steps
`Network`
* Prefer HTTP 2 for better performance - supports Multiplexing ( single TCP connection for multiple requests & response )
* compressing the headers using header compression when you're requesting data from the server
* modern compression - brotli, better than gzip
* server caching
* Image optimization
* Bundle splitting- lazy load
* compress everything
* apollo caching - caching built in graphQL

`Rendering`

* Mobile friendly
* smart caching in client
* utilize localstorage session storage, cookie storage
* success error & loading states
* Server side rendering
* Defer non critical resources
* focus on above the fold content - focus on whats on users screen
* calculate time to interactive - calculate first contentful paint, log when component rendered with data
* Preload JS when needed
* Import only what you need
* Tree shaking, eliminate dead code
* Virtualization
* CSS - avoid reflows -
* Debounce, throttle

### 9. Core web vitals

Core Web Vitals are a set of specific factors that Google considers essential for user experience on the web. They are part of Google's broader initiative to improve web performance and user satisfaction. Core Web Vitals focus on three key aspects of web page experience: `loading`, `interactivity`, and `visual stability`

`LCP - Largest contentful paint ( Loading performance) < 2.5s`
> * Reduce unused JS
> * Reduce render blocking resources
> * Reduce unused css
> * minify css, JS

`INP - Interaction to Next Paint ( Interactivity )  < 200ms` 
> * Minimize dom size

`CLS - Cumulative Layout Shift ( Visual stability ) < 0.1`
> * Images without dimensions. 
> * Ads, embeds, and iframes without dimensions. 
> * Dynamically injected content such as ads, embeds, and iframes without dimensions. 
> * Web fonts.

`Tools`
> * chrome devtools
> * lighthouse
> * crux data in pagespeed insights

1. ### code management tools- NX
1. ### NextJS
1. ### Server side rendering
1. ### Hydration
1. ### scalability 
1. ### design patterns
1. ### Authorization
1. ### Authentication
1. ### CORS
1. ### A/B testing
1. ### LocalStorage, sessionStorage, cookies
1. ### JWT
1. ### GraphQL
1. ### React Query
1. ### CMS
1. ### XSS

## React
### Immutable.js
### Redux
### Redux toolkit
### Thunk/ Saga
### WCAG
### OAuth
### NodeJS
### Hooks
### APIS
### Interceptors
### Fragments
### Class vs functional components
### pure components
### Higher Order Component
### npm/ yarn

## Javascript
Callback function
Async function / await
Spread, rest, destructure, default - example
promise
setTimeout, interval
hoisting
var, let, const
closure
currying
protoype inheritance

## Typescript

## CSS
### CSS frameworks
### SASS/SCSS
### styled components
### emotion
### Position Attributes 
### Pseudo-Element and Pseudo-Class:
### Box model
### 


## Testing
### Unit testing - 
### Integration testing
### E2E
### Cypress
### React testing library
