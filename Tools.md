## 1. Performance monitoring tools

1. **Chrome DevTools**:
   - **Performance Tab**: Network throttling, CPU throttling - technique used to intentionally limit or reduce the speed and quality of a network connection for testing, optimization, or simulation purposes. It involves artificially decreasing the available network bandwidth, increasing latency, and introducing packet loss to mimic conditions similar to those encountered in real-world, often suboptimal, network environments.

2. **React Profiler**:
   - React Profiler is a built-in tool for React developers. It helps you analyze the component rendering times, identify re-renders, and pinpoint performance issues. 
- Flamegraph - why did this render, rendered at time
- Ranked
- Timeline

3. **Lighthouse**:
   - Lighthouse is an open-source tool for auditing and improving web page quality. It evaluates your application's performance, accessibility, best practices, and more. Lighthouse is available in Chrome DevTools and as a standalone tool.

- it shows Performance, accessibility, SEO,  Best Practice, Progressive Web APP 

- Under performance - perofrmance score will be calculated, first contentful paint, Largest contentful paint, Cumulative layout shift, speed index, it shows ooportunities to improve

4. **Web Vitals**:
   - Web Vitals are a set of user-centric metrics introduced by Google that measure key aspects of web performance. Tools like Web Vitals extensions for browsers help you monitor and improve metrics like Largest Contentful Paint (LCP) < 2.5 seconds, First Input Delay (FID) < 100 milliseconds, and Cumulative Layout Shift (CLS) <0.1

5. **Performance Budgeting**:
   - Establishing a performance budget is an effective way to track and limit the size and number of assets (e.g., JavaScript, CSS, images) your application loads. Tools like Webpack Bundle Analyzer and Source Map Explorer can help you analyze bundle sizes and enforce budget limits.


```javascript
const webpack = require('webpack');

module.exports = {
  // Other Webpack configuration settings

  performance: {
    hints: process.env.NODE_ENV === 'production' ? 'warning' : false,
    maxAssetSize: 250000, // 250 KB (in bytes)
    maxEntrypointSize: 250000, // 250 KB (in bytes)

  },

  optimization: {
    usedExports: true, // Enable the usedExports optimization
  },
  plugins: [
    // Other plugins
    new BundleAnalyzerPlugin(), // Optional: Generates a bundle report for analysis
  ],
};
```

6. **React DevTools**:
   - React DevTools, a browser extension, provides insights into the component tree, state, and props of your React application. It's valuable for debugging and optimizing React-specific aspects of your application.

7. **Third-Party Performance Tools**:
   - Tools like Pingdom, GTmetrix, and WebPageTest allow you to analyze your web application's performance from external perspectives. They provide insights into loading times, asset sizes, and server response times.

8. **Webpack Analyzers**:
   - Tools like Webpack Bundle Analyzer and source-map-explorer can help you visualize and analyze the size and dependencies of your JavaScript bundles.

## 2. Security auditing tools

Performing security auditing in a React application is crucial to identify and mitigate potential security vulnerabilities. There are several tools and resources available for security auditing in React applications:

1. **Static Code Analysis Tools:**
   - ESLint: A popular JavaScript linter that can be extended with security-related rules.
   - TSLint: Linter for TypeScript code that includes security-focused rules.

eslint-plugin-security && eslint-plugin-xss

```jsx
no-eval: To prevent the use of eval(), which can introduce security vulnerabilities.
no-inner-declarations: To prevent variable or function declarations within a block.
no-new-func: To disallow the use of the Function constructor.
```

2. **Dependency Scanning Tools:**
   - npm audit A built-in tool for auditing Node.js packages and identifying known vulnerabilities.
   - Snyk A tool to identify and fix security vulnerabilities in open-source dependencies.

3. **Security Testing Tools:**
   - OWASP ZAP: An open-source penetration testing tool for finding vulnerabilities in web applications.
   - Fortify - Static code analysis tool which lists down all vulnerabilties and possible fix
   - JAF - JET Audit framework

4. **Dynamic Application Security Testing (DAST) Tools:**
   - [Burp Suite](https://portswigger.net/burp): A security testing tool for scanning web applications for vulnerabilities.
   - [Netsparker](https://www.netsparker.com/): A web application security scanner that can identify security flaws.

5. **Security Headers Analysis:**
   - [SecurityHeaders.io](https://securityheaders.com/): An online tool to analyze HTTP response headers for security issues.
   - [Mozilla Observatory](https://observatory.mozilla.org/): An online scanner that checks for various security headers and configurations.

6. **Content Security Policy (CSP) Testing:**
   - CSP Evaluator A tool to evaluate your website's Content Security Policy.
   - CSP Builder: A tool to help generate Content Security Policy headers.

7. **Secure Coding Guides and Checklists:**
   - OWASP Top Ten The top ten web application security risks.
   
8. **Code Quality and Best Practices Tools:**
   - SonarQube A code quality and security analysis tool that supports multiple languages.
 
9. **Secure Authentication Libraries:**
    - Use libraries like [Auth0](https://auth0.com/), [Okta](https://www.okta.com/), or [Firebase Authentication](https://firebase.google.com/docs/auth) for secure user authentication and authorization.


### Testing

### GIT

### git pull 
fetches changes from a remote repository and merges them into the current branch.

### git fetch
 only fetches changes from a remote repository but does not perform the merge. It allows you to see what changes are available before merging.

### git cherrypick

"cherry-picking" refers to the process of selecting and applying a specific commit from one branch to another. It allows you to take a single commit (or a range of commits) from one branch and apply it to another branch. This can be useful when you want to bring in a specific change from one branch without merging the entire branch.

```jsx 
git cherry-pick <commit-SHA>
```
