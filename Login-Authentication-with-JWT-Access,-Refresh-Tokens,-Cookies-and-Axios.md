# INTERCEPTORS

* In a React application, interceptors are commonly used with axios for handling HTTP requests and responses globally. Axios interceptors allow you to run your custom code or modify the request/response before it is handled by then or catch.

### Steps to Add Axios Interceptors in a React Application
* Install Axios
* Create an Axios Instance
* Add Interceptors to the Axios Instance
* Use the Axios Instance in Your Components

1. Install Axios
```jsx
npm install axios
```
2. Create an Axios Instance
Create an Axios instance where you can add your interceptors.

```jsx
// axiosInstance.js
import axios from 'axios';

const axiosInstance = axios.create({
  baseURL: 'https://jsonplaceholder.typicode.com',
  // You can set headers or other default configurations here
});

export default axiosInstance;
```
3. Add Interceptors to the Axios Instance
You can add request and response interceptors to the Axios instance to handle specific logic for each request or response.

```jsx
// axiosInstance.js
import axios from 'axios';

const axiosInstance = axios.create({
  baseURL: 'https://jsonplaceholder.typicode.com',
});

// Request interceptor
axiosInstance.interceptors.request.use(
  (config) => {
    // Add logic before the request is sent, such as adding authentication headers
    console.log('Request Interceptor:', config);
    // Example: Adding an Authorization header
    config.headers['Authorization'] = 'Bearer your_token';
    return config;
  },
  (error) => {
    // Do something with request error
    return Promise.reject(error);
  }
);

// Response interceptor
axiosInstance.interceptors.response.use(
  (response) => {
    // Any status code that lie within the range of 2xx cause this function to trigger
    console.log('Response Interceptor:', response);
    return response;
  },
  (error) => {
    // Any status codes that falls outside the range of 2xx cause this function to trigger
    // Handle response error
    console.error('Response Interceptor Error:', error);
    return Promise.reject(error);
  }
);

export default axiosInstance;
```
4. Use the Axios Instance in Your Components
Import the Axios instance in your components and use it to make API calls.

```jsx
// App.js
import React, { useEffect, useState } from 'react';
import axiosInstance from './axiosInstance';

const App = () => {
  const [posts, setPosts] = useState([]);

  useEffect(() => {
    const fetchPosts = async () => {
      try {
        const response = await axiosInstance.get('/posts');
        setPosts(response.data);
      } catch (error) {
        console.error('Error fetching posts:', error);
      }
    };

    fetchPosts();
  }, []);

  return (
    <div>
      <h1>Posts</h1>
      <ul>
        {posts.map((post) => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
    </div>
  );
};

export default App;
```

### Benefits of Using Interceptors
* `Centralized Error Handling`: Handle all errors in one place instead of catching them in every request.
* `Authentication`: Automatically add authentication headers or tokens to every request.
* `Logging`: Log every request and response for debugging purposes.
* `Data Transformation`: Transform request data before sending it or transform response data before passing it to the application.


<html>
<body>
<!--StartFragment--><h2 data-start="652" data-end="715">🔐 1. <strong data-start="661" data-end="715">Login Authentication Flow: High-Level Architecture</strong></h2>
<h3 data-start="717" data-end="737">✅ Typical Steps:</h3>
<ol data-start="739" data-end="1249">
<li data-start="739" data-end="799">
<p data-start="742" data-end="799"><strong data-start="742" data-end="770">User submits credentials</strong> (username/email &amp; password).</p>
</li>
<li data-start="800" data-end="888">
<p data-start="803" data-end="888"><strong data-start="803" data-end="837">Front end sends a POST request</strong> to the backend login endpoint (<code data-start="869" data-end="886">/api/auth/login</code>).</p>
</li>
<li data-start="889" data-end="997">
<p data-start="892" data-end="997"><strong data-start="892" data-end="925">Backend validates credentials</strong>, generates an <strong data-start="940" data-end="956">access token</strong> (JWT or session cookie), and returns it.</p>
</li>
<li data-start="998" data-end="1088">
<p data-start="1001" data-end="1088"><strong data-start="1001" data-end="1035">Front end stores token/session</strong>, updates the UI state to reflect the logged-in user.</p>
</li>
<li data-start="1089" data-end="1183">
<p data-start="1092" data-end="1183">On every <strong data-start="1101" data-end="1123">subsequent request</strong>, the token is sent in headers or automatically via cookies.</p>
</li>
<li data-start="1184" data-end="1249">
<p data-start="1187" data-end="1249"><strong data-start="1187" data-end="1197">Logout</strong> clears token/cookie and resets the front-end state.</p>
</li>
</ol>
<hr data-start="1251" data-end="1254">
<h2 data-start="1256" data-end="1294">🧠 2. <strong data-start="1265" data-end="1294">Authentication Strategies</strong></h2>
<h3 data-start="1296" data-end="1339">A. <strong data-start="1303" data-end="1339">Token-Based Authentication (JWT)</strong></h3>
<ul data-start="1341" data-end="1478">
<li data-start="1341" data-end="1426">
<p data-start="1343" data-end="1426">Front end stores a <strong data-start="1362" data-end="1369">JWT</strong> and sends it via <code data-start="1387" data-end="1418">Authorization: Bearer &lt;token&gt;</code> header.</p>
</li>
<li data-start="1427" data-end="1478">
<p data-start="1429" data-end="1478">Used in SPAs (React/Vue/Angular) and mobile apps.</p>
</li>
</ul>
<h3 data-start="1480" data-end="1535">B. <strong data-start="1487" data-end="1535">Cookie-Based Authentication (Session Cookie)</strong></h3>
<ul data-start="1537" data-end="1666">
<li data-start="1537" data-end="1608">
<p data-start="1539" data-end="1608">Backend sets an <strong data-start="1555" data-end="1582">HttpOnly, Secure cookie</strong> (server-managed session).</p>
</li>
<li data-start="1609" data-end="1666">
<p data-start="1611" data-end="1666">Automatically sent with every request from the browser.</p>
</li>
</ul>
<hr data-start="1668" data-end="1671">
<h2 data-start="1673" data-end="1728">🔧 3. <strong data-start="1682" data-end="1728">React Front-End Implementation (JWT-based)</strong></h2>
<h3 data-start="1730" data-end="1759">🔐 A. <strong data-start="1740" data-end="1759">Login Component</strong></h3>
<pre class="overflow-visible!" data-start="1761" data-end="2197"><div class="contain-inline-size rounded-2xl border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-2xl">js</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-keyword">async</span></span><span> </span><span><span class="hljs-keyword">function</span></span><span> </span><span><span class="hljs-title function_">handleLogin</span></span><span>(</span><span><span class="hljs-params">e</span></span><span>) {
  e.</span><span><span class="hljs-title function_">preventDefault</span></span><span>();

  </span><span><span class="hljs-keyword">const</span></span><span> response = </span><span><span class="hljs-keyword">await</span></span><span> </span><span><span class="hljs-title function_">fetch</span></span><span>(</span><span><span class="hljs-string">'/api/login'</span></span><span>, {
    </span><span><span class="hljs-attr">method</span></span><span>: </span><span><span class="hljs-string">'POST'</span></span><span>,
    </span><span><span class="hljs-attr">headers</span></span><span>: { </span><span><span class="hljs-string">'Content-Type'</span></span><span>: </span><span><span class="hljs-string">'application/json'</span></span><span> },
    </span><span><span class="hljs-attr">body</span></span><span>: </span><span><span class="hljs-title class_">JSON</span></span><span>.</span><span><span class="hljs-title function_">stringify</span></span><span>({ email, password })
  });

  </span><span><span class="hljs-keyword">const</span></span><span> data = </span><span><span class="hljs-keyword">await</span></span><span> response.</span><span><span class="hljs-title function_">json</span></span><span>();

  </span><span><span class="hljs-keyword">if</span></span><span> (response.</span><span><span class="hljs-property">ok</span></span><span>) {
    </span><span><span class="hljs-variable language_">localStorage</span></span><span>.</span><span><span class="hljs-title function_">setItem</span></span><span>(</span><span><span class="hljs-string">'token'</span></span><span>, data.</span><span><span class="hljs-property">token</span></span><span>);
    </span><span><span class="hljs-title function_">setAuth</span></span><span>(</span><span><span class="hljs-literal">true</span></span><span>); </span><span><span class="hljs-comment">// update global auth state</span></span><span>
  } </span><span><span class="hljs-keyword">else</span></span><span> {
    </span><span><span class="hljs-title function_">setError</span></span><span>(data.</span><span><span class="hljs-property">message</span></span><span>);
  }
}
</span></span></code></div></div></pre>
<blockquote data-start="2199" data-end="2327">
<p data-start="2201" data-end="2327">"Storing tokens in <code data-start="2220" data-end="2234">localStorage</code> is common but insecure — they can be stolen via XSS. Prefer <code data-start="2295" data-end="2313">HttpOnly cookies</code> if possible."</p>
</blockquote>
<hr data-start="2329" data-end="2332">
<h3 data-start="2334" data-end="2355">🧠 Best Practice:</h3>
<pre class="overflow-visible!" data-start="2356" data-end="2470"><div class="contain-inline-size rounded-2xl border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-2xl">js</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-comment">// Prefer server-set HttpOnly cookies</span></span><span>
</span><span><span class="hljs-title class_">Set</span></span><span>-</span><span><span class="hljs-title class_">Cookie</span></span><span>: access_token=abc123; </span><span><span class="hljs-title class_">HttpOnly</span></span><span>; </span><span><span class="hljs-title class_">Secure</span></span><span>; </span><span><span class="hljs-title class_">SameSite</span></span><span>=</span><span><span class="hljs-title class_">Strict</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2472" data-end="2475">
<h3 data-start="2477" data-end="2547">🔄 B. <strong data-start="2487" data-end="2547">Maintaining Auth State (React Context / Redux / Zustand)</strong></h3>
<pre class="overflow-visible!" data-start="2549" data-end="2918"><div class="contain-inline-size rounded-2xl border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-2xl">js</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-keyword">const</span></span><span> </span><span><span class="hljs-title class_">AuthContext</span></span><span> = </span><span><span class="hljs-title function_">createContext</span></span><span>();

</span><span><span class="hljs-keyword">function</span></span><span> </span><span><span class="hljs-title function_">AuthProvider</span></span><span>(</span><span><span class="hljs-params">{ children }</span></span><span>) {
  </span><span><span class="hljs-keyword">const</span></span><span> [isAuthenticated, setAuth] = </span><span><span class="hljs-title function_">useState</span></span><span>(</span><span><span class="hljs-literal">false</span></span><span>);

  </span><span><span class="hljs-title function_">useEffect</span></span><span>(</span><span><span class="hljs-function">() =&gt;</span></span><span> {
    </span><span><span class="hljs-keyword">const</span></span><span> token = </span><span><span class="hljs-variable language_">localStorage</span></span><span>.</span><span><span class="hljs-title function_">getItem</span></span><span>(</span><span><span class="hljs-string">'token'</span></span><span>);
    </span><span><span class="hljs-title function_">setAuth</span></span><span>(!!token);
  }, []);

  </span><span><span class="hljs-keyword">return</span></span><span> (
    </span><span><span class="language-xml"><span class="hljs-tag">&lt;<span class="hljs-name">AuthContext.Provider</span></span></span></span><span> </span><span><span class="hljs-attr">value</span></span><span>=</span><span><span class="hljs-string">{{</span></span><span> </span><span><span class="hljs-attr">isAuthenticated</span></span><span>, </span><span><span class="hljs-attr">setAuth</span></span><span> }}&gt;
      {children}
    </span><span><span class="hljs-tag">&lt;/<span class="hljs-name">AuthContext.Provider</span></span></span><span>&gt;
  );
}
</span></span></code></div></div></pre>
<hr data-start="2920" data-end="2923">
<h2 data-start="2925" data-end="2968">🧾 4. <strong data-start="2934" data-end="2968">Making Authenticated API Calls</strong></h2>
<h3 data-start="2970" data-end="2983">With JWT:</h3>
<pre class="overflow-visible!" data-start="2984" data-end="3118"><div class="contain-inline-size rounded-2xl border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-2xl">js</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-keyword">const</span></span><span> token = </span><span><span class="hljs-variable language_">localStorage</span></span><span>.</span><span><span class="hljs-title function_">getItem</span></span><span>(</span><span><span class="hljs-string">'token'</span></span><span>);

</span><span><span class="hljs-title function_">fetch</span></span><span>(</span><span><span class="hljs-string">'/api/user'</span></span><span>, {
  </span><span><span class="hljs-attr">headers</span></span><span>: {
    </span><span><span class="hljs-title class_">Authorization</span></span><span>: </span><span><span class="hljs-string">`Bearer <span class="hljs-subst">${token}</span></span></span><span>`
  }
});
</span></span></code></div></div></pre>
<blockquote data-start="3120" data-end="3212">
<p data-start="3122" data-end="3212">"Always check token expiration before sending requests. Consider automatic token refresh."</p>
</blockquote>
<hr data-start="3214" data-end="3217">
<h2 data-start="3219" data-end="3247">🧼 5. <strong data-start="3228" data-end="3247">Logout Handling</strong></h2>
<pre class="overflow-visible!" data-start="3249" data-end="3380"><div class="contain-inline-size rounded-2xl border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-2xl">js</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-keyword">function</span></span><span> </span><span><span class="hljs-title function_">handleLogout</span></span><span>(</span><span><span class="hljs-params"></span></span><span>) {
  </span><span><span class="hljs-variable language_">localStorage</span></span><span>.</span><span><span class="hljs-title function_">removeItem</span></span><span>(</span><span><span class="hljs-string">'token'</span></span><span>);
  </span><span><span class="hljs-title function_">setAuth</span></span><span>(</span><span><span class="hljs-literal">false</span></span><span>); </span><span><span class="hljs-comment">// reset UI state</span></span><span>
  </span><span><span class="hljs-title function_">navigate</span></span><span>(</span><span><span class="hljs-string">'/login'</span></span><span>);
}
</span></span></code></div></div></pre>
<p data-start="3382" data-end="3399">If using cookies:</p>
<pre class="overflow-visible!" data-start="3400" data-end="3475"><div class="contain-inline-size rounded-2xl border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-2xl">js</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-title function_">fetch</span></span><span>(</span><span><span class="hljs-string">'/api/logout'</span></span><span>, { </span><span><span class="hljs-attr">method</span></span><span>: </span><span><span class="hljs-string">'POST'</span></span><span>, </span><span><span class="hljs-attr">credentials</span></span><span>: </span><span><span class="hljs-string">'include'</span></span><span> });
</span></span></code></div></div></pre>
<hr data-start="3477" data-end="3480">
<h2 data-start="3482" data-end="3539">🛡️ 6. <strong data-start="3492" data-end="3539">Security Measures (as a Principal Engineer)</strong></h2>
<h3 data-start="3541" data-end="3563">✅ Recommendations:</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Concern | Front-End Practice
-- | --
XSS | Never store tokens in localStorage; escape all inputs
CSRF | Use SameSite=Strict cookies; send CSRF tokens in headers
Session Hijack | Use HttpOnly, Secure, SameSite flags on cookies
Token Expiry | Implement token refresh mechanism (silent or via refresh endpoint)
Role-based Access | Use access control at both UI (hide buttons) and server (enforce)
Avoid storing sensitive data in front-end | Don’t store user roles, passwords, or email addresses insecurely

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="4155" data-end="4158">
<h2 data-start="4160" data-end="4188">🔄 7. <strong data-start="4169" data-end="4188">Advanced Topics</strong></h2>
<h3 data-start="4190" data-end="4215">🔄 Token Refresh Flow</h3>
<ul data-start="4216" data-end="4387">
<li data-start="4216" data-end="4281">
<p data-start="4218" data-end="4281">Use <strong data-start="4222" data-end="4250">short-lived access token</strong> + <strong data-start="4253" data-end="4281">long-lived refresh token</strong></p>
</li>
<li data-start="4282" data-end="4387">
<p data-start="4284" data-end="4297">On 401 error:</p>
<ol data-start="4300" data-end="4387">
<li data-start="4300" data-end="4335">
<p data-start="4303" data-end="4335">Send refresh token to <code data-start="4325" data-end="4335">/refresh</code></p>
</li>
<li data-start="4338" data-end="4361">
<p data-start="4341" data-end="4361">Get new access token</p>
</li>
<li data-start="4364" data-end="4387">
<p data-start="4367" data-end="4387">Retry failed request</p>
</li>
</ol>
</li>
</ul>
<h3 data-start="4389" data-end="4416">🔐 OAuth &amp; Social Login</h3>
<ul data-start="4417" data-end="4596">
<li data-start="4417" data-end="4476">
<p data-start="4419" data-end="4476">Use <code data-start="4423" data-end="4438">window.open()</code> or redirects to Google/Facebook login</p>
</li>
<li data-start="4477" data-end="4523">
<p data-start="4479" data-end="4523">Handle the OAuth callback and extract tokens</p>
</li>
<li data-start="4524" data-end="4596">
<p data-start="4526" data-end="4596">Avoid leaking tokens in URL (<code data-start="4555" data-end="4561">hash</code> fragments instead of query params)</p>
</li>
</ul>
<h3 data-start="4598" data-end="4638">🧾 Multi-Factor Authentication (MFA)</h3>
<ul data-start="4639" data-end="4735">
<li data-start="4639" data-end="4682">
<p data-start="4641" data-end="4682">After password login, prompt for OTP code</p>
</li>
<li data-start="4683" data-end="4735">
<p data-start="4685" data-end="4735">Integrate with TOTP apps or SMS/email verification</p></li></ul><!--EndFragment-->
</body>
</html>