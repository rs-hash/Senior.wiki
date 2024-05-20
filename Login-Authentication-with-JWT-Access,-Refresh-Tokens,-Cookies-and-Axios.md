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
