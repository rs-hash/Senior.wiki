# BASICS
## INTRO
## AMP
### story
* Firstly, our project uses Bloomreach CMS as the backbone of our content management strategy. It allows us to efficiently create, manage, and deliver content across various channels, ensuring a seamless user experience.

* On the front-end side, we utilize React extensively. React's component-based architecture empowers us to build highly interactive and scalable user interfaces. Its virtual DOM and state management capabilities are good for responsive single-page applications.

* Complementing React, we use web components for reusable and encapsulated UI elements. These components promote modularity and reusability, enhancing the maintainability of our codebase.

* Our server-side templating is handled efficiently with FreeMarker templates where data from the backend CMS or other data sources is fetched and integrated into the templates. placeholders or markers in the FreeMarker templates are where React components will be rendered & enable us to generate dynamic HTML content .

* In our development workflow, Jenkins serves as our automation server for continuous integration and delivery. It automates our build, test, and deployment processes, ensuring code quality and facilitating collaboration among team members.

* For testing, we rely on Jest and React Testing Library. Jest, being a robust JavaScript testing framework, allows us to write comprehensive unit tests for React components and utilities. React Testing Library complements this by emphasizing user interactions and behavior testing, contributing to our test-driven development approach.

* To manage our assets, optimize code, and handle dependencies, we use Webpack as our module bundler and build tool. Webpack's features like code splitting, asset optimization, and hot module replacement streamline our development workflow and enhance performance.

* Overall, our tech stack is carefully orchestrated to deliver a scalable, performant, and maintainable web application. The integration of these technologies enables us to meet business objectives, maintain code quality, and ensure a delightful user experience for our audience."



### other 
* We use Bloomreach CMS for backend content management, content creators use it to update the content
* Front-end of the project is built using a combination of FreeMarker, React, and web components, redesign is aiming to make more of React components
* FreeMarker is used for server-side templating ( content comes from the backend / server ) and how it integrates with the backend CMS.
* FreeMarker templates are processed on the server-side, where data from the backend CMS or other data sources is fetched and integrated into the templates.
* Use FreeMarker templates (*.ftl files) to create the basic structure of your web page or component on the server side.
* Insert placeholders or markers in the FreeMarker templates where React components will be rendered.
* Use FreeMarker to pass data from the server to your React components
* I've done performance optimization - improving CLS
* Fixed issue- flash of unstyled content
* Deployed newsroom branch of ameriprise
* Integrated progressive web app features

## OTHER EXPERIENCE
## RECENT CHALLENGES

## TOOLS


### user engagementt, monitoring, accessibility, performance, security
## React components - examples
## Performance story

`Initial Assessment and Benchmarking:`

* Start by mentioning the importance of conducting an initial assessment of the application's current performance using tools like Lighthouse, PageSpeed Insights, or WebPageTest.
* Explain the significance of benchmarking key performance metrics such as load time, time to interactive, first contentful paint, and overall page size.

`Code Optimization:`

* Discuss techniques for optimizing code, such as minification, compression, and tree shaking to reduce file sizes and improve load times.
* Highlight the importance of optimizing images and other media assets using formats like WebP, lazy loading, and responsive image techniques.
* Mention code splitting and bundling strategies using tools like Webpack to reduce initial load times and improve resource utilization.

`Critical Rendering Path Optimization:`

* Explain how optimizing the critical rendering path by minimizing render-blocking resources, leveraging browser caching, and using asynchronous loading techniques can speed up page rendering.
* Discuss the benefits of inlining critical CSS and deferring non-critical CSS and JavaScript to prioritize above-the-fold content and reduce render-blocking.

`Network and Server Optimization:`

* Touch upon optimizing network requests by reducing the number of HTTP requests, using HTTP/2 for multiplexing and server push, and implementing resource hints like preload and prefetch.
* Highlight the importance of server-side optimizations such as caching, CDN (Content Delivery Network) utilization, and Gzip compression to improve response times and reduce latency.

`Performance Monitoring and Analysis:`

* Emphasize the role of continuous performance monitoring using tools like New Relic, Datadog, or Google Analytics to track performance metrics, identify bottlenecks, and monitor real user experiences.
* Mention the use of A/B testing, heatmaps, and user session recordings to gather insights and make data-driven decisions for performance optimizations.

`Accessibility and SEO Considerations:`

* Address the importance of optimizing for accessibility and SEO (Search Engine Optimization) as part of overall performance improvements, including semantic HTML, proper use of headings, alt text for images, and structured data.
* Explain how improving accessibility and SEO can indirectly impact performance by enhancing user experience and search engine visibility.

`Scalability and Progressive Enhancement:`

* Discuss strategies for designing scalable and resilient front-end architectures, including component-based development, lazy loading, code splitting, and progressive enhancement techniques.
* Highlight the benefits of server-side rendering (SSR) or hybrid rendering for improving initial load times, especially for content-rich applications.

## Accessibility- story
* Accessibility tree
* semantic HTML <nav> <header> <main> <section>
* Chrome dev tools - we can enable accessibility tree to view the tree
* contrast checkers
* WCAG levels - A ( not accessible) AA- (Accessible) AAA -( Ideal )
* Minimun contrast for normal text (AA requirement) = `4.5:1`, ideal value `7:1`
* alt is needed for all images but not for decorative images
* Control elements like link, button - label should be readable
* best for an input to have both title &placeholder, title>> placeholder
* px to rem units
* only 1 H1 in page, consecutive headings -h1, h2,h3
* ARIA - Accessible Rich Internet Applications
* ARIA used, when we arent using semantic html
* aria-label not required when we have label already
* aria-live="polite / assertive"
* skip-link
<div> -> <button> <div role="button" tabindex=0>


## Security - story - secure checkout payment methods
## Design patterns
## Compare React & other Librarries
## REdux and other state management tools, Redux, React Query
## Typescript
## Add to cart, checkout, sameday delivery, search and other design concepts

## Behavioural
* tech stack - 
* built cool - 
* challenges faced -
* collaborate -
* how do you resolve conflicts
* criticism
*

## Front-end Frameworks and Libraries:

* `React, Vue.js, Angular`: These frameworks/libraries provide structured ways to build interactive user interfaces and manage state efficiently.
* `Next.js, Nuxt.js`: Frameworks built on top of React and Vue.js respectively, offering `server-side rendering (SSR), static site generation (SSG)`, and other performance optimizations.
* `Redux, Vuex, NgRx`: State management libraries for managing complex application states, such as user sessions, shopping carts, and UI states.
## Newly learnt
* breadcrumbs to timestams added in performance panel
* cross site cookies are gonna be deprecated soon - we can find by samesite = none
## Performance Optimization:

* `core web vitals`:'LCP, INP, CLS`, Loading, interactivity, stability
* `optimize images and media`- WebP, lazy load, src-set, sizes, compress, loading='lazy', react-lazy-load-image-component, placeholder image, blur
* Eliminate `Render blocking resources`
* Remove unused css `purgeCSSPlugin`
* Server caching, client caching
* `cdn`
* `http2`
* `Webpack, Rollup`: Bundlers to optimize and bundle JavaScript, CSS, and assets for production.
* `Code splitting`: Technique to split the code into smaller chunks and load them on demand, improving initial load times.
* `Lazy loading`: Loading components or assets only when they are needed, reducing initial page load size.
* `Service Workers`: Utilized for caching assets and enabling offline functionality.
* `Image optimization tools`: Tools like ImageMagick, Squoosh, or services like Cloudinary for optimizing images to reduce file size without compromising quality.
* elements affect LCP : `image`, `block` , `video`, `background-image`
* improve LCP : `responsive images`, `compress`, `WebP`, `image cdn`, `server-push` - push critical content by server, `http2`
* Improve CLS - `width, height`, `skeleton pattern`, `reserved space for banners & dynamic content` `aspect-ratio` for images, use low resolution placeholder images till it loads
* `pageSpeed, Lighthouse, Performance Insights, devtools performance, web-vitals extension`- timings section shows First Paint, Largest Contentful paint and the node  Layoutshift. It has Network, Animation, Layout shift, Frames,Main - task & timings, `Crux - chrome user experience data`
* `Virtualize large lists`
## API Integration:

* `Axios, Fetch API`: Libraries for making HTTP requests and handling API integrations.
* `GraphQL`: A query language for APIs that allows front-end developers to request only the data they need, improving performance and reducing over-fetching.
* `API mocking tools`: Tools like JSONPlaceholder or MirageJS for mocking API responses during development and testing.
## Security:

* `dom-purify`
* `npm-outdated`, `npm-audit`
* `CSP` to avoid XSS
* `Fortify`, `JAF`
* `Content Security Policy (CSP)`: Setting policies to mitigate XSS attacks by controlling which resources can be loaded on a page.
* `Cross-Origin Resource Sharing (CORS)`: Configuring server-side policies to control access to resources from different origins.
* `Data encryption`: Using HTTPS to encrypt data in transit and implementing encryption standards for sensitive data storage.
## Testing and Debugging:

* `Jest, Mocha, Jasmine`: Testing frameworks for writing and running unit tests, integration tests, and end-to-end tests.
* `React Testing Library, Vue Test Util`s: Libraries for testing React and Vue components.
* `Browser DevTools`: Utilizing browser developer tools for debugging, performance profiling, and inspecting network requests.
## Monitoring and Analytics:

* `Google Analytics, Mixpanel, Segment`: Tools for tracking user behavior, analyzing traffic, and gathering insights for optimization.
* Error tracking tools: Tools like Sentry, Rollbar, or Bugsnag for monitoring and tracking errors in production.
## Deployment and Continuous Integration:

* `Git, GitHub, GitLab`: Version control systems and platforms for collaboration and code management.
* `CI/CD pipelines`: Using tools like `Jenkins, GitLab CI/CD, or GitHub Actions` for automated testing, building, and deploying front-end code.
* `Containerization`: `Docker` for containerizing applications and ensuring consistency across development, testing, and production environments.
## Accessibility:
* [react-axe] is a library that audits a React application and logs any accessibility issues to the Chrome DevTools console. 
* It uses the open-source [axe](https://github.com/dequelabs/axe-core) testing library to flag any issues and their severity.
* `eslint-plugin-jsx-a11y` is an ESLint plugin that identifies and enforces a number of accessibility rules directly in your JSX.
* `Lighthouse`: A tool for auditing web page accessibility, performance, SEO, and best practices.
* `Screen readers`: Testing with screen readers like `NVDA, VoiceOver, JAWS` to ensure accessibility for users with disabilities.
* `Semantic HTML, ARIA`: Using semantic HTML elements and ARIA attributes for better accessibility and screen reader compatibility.

# ADD TO CART

## User Interface Design:

* `Add to Cart Button`: Design a prominent and intuitive "Add to Cart" button that is easily accessible on product detail pages.
* `Feedback and Confirmation`: Provide immediate feedback to the user upon adding an item to the cart, such as a toast notification or a subtle animation on the cart icon.
* `Cart Preview`: Consider implementing a cart preview feature that shows a summary of items in the cart when the user hovers over or clicks on the cart icon.
## Front-end Logic:

* `Handling Quantity`: Allow users to specify the quantity of items they want to add to the cart.
* `Inventory Check`: Implement logic to check product availability and display appropriate messages if a product is out of stock.
* `Variants and Options`: If products have variants (e.g., size, color), provide selectors or dropdowns for users to choose their preferred options before adding to the cart.
* `Guest vs. Logged-in Users`: Handle scenarios differently for guest users (not logged in) and logged-in users (with a user account). For example, you may want to save cart items temporarily for guests and persist them upon login.
* Persist the cart state on the server-side, either in a `session storage (for guest users)` or in a `user-specific database (for logged-in users)`

### Guest users
* Store cart items temporarily in `local storage or session storage` on the client-side.
* Use a `unique identifier (e.g., session ID)` to associate cart items with guest users.
* Upon user registration or login,` transfer the guest cart items to the user's permanent cart` in the backend.

### Logged in users
* Store cart items in the `backend database` linked to the user's account.
* Maintain a separate cart state for each user, allowing them to add, remove, and update items independently.
* Use `authentication tokens or session cookies` to identify logged-in users and retrieve their cart data securely.
## State Management:

* `Local State`: Use local state management (e.g., React's useState hook) for managing cart items within the product detail page or modal.
* `Global State`: Consider using a global state management solution (e.g., Redux, Context API) to manage cart state across multiple pages and components, ensuring consistency and accessibility.
## Backend Integration:

* `API Endpoints`: Integrate with backend APIs that handle cart operations, such as adding items to the cart, updating quantities, removing items, and retrieving cart data.
* `Session Management`: Maintain cart state per user session to ensure persistence across visits and devices.
* `Concurrency Handling`: Implement mechanisms to handle concurrent cart updates, such as optimistic UI updates and resolving conflicts gracefully.
## Performance Optimization:

* `Lazy Loading`: Optimize the loading of cart-related components and data to improve initial page load times.
* `Caching`: Cache cart data where appropriate to reduce server requests and improve responsiveness.
* `Minimize Re-renders`: Use memoization techniques (e.g., useMemo, useCallback) to prevent unnecessary re-renders of cart-related components.
## Error Handling and Validation:

* `Input Validation`: Validate user input (e.g., quantity) to prevent invalid data submissions.
* `Error Messages`: Display clear error messages and handling when adding items to the cart fails (e.g., due to network issues, server errors, or business logic constraints).
## Cross-platform and Browser Compatibility:

* Ensure the "Add to Cart" flow works seamlessly across different devices `(desktop, mobile, tablet)` and browsers (Chrome, Firefox, Safari, Edge) by testing and optimizing for various screen sizes and user interactions.
## Analytics and Tracking:

* Integrate analytics tools (e.g., Google Analytics, Mixpanel) to track user interactions with the "Add to Cart" feature, including conversion rates, cart abandonment rates, and user journey analysis.
* Use event tracking to capture specific actions such as adding items to the cart, updating quantities, and completing the checkout process.
## Accessibility:

* Ensure the "Add to Cart" flow is accessible to users with disabilities by following WCAG guidelines, providing keyboard navigation, and using semantic HTML elements with appropriate ARIA attributes.
## Testing and QA:

* Conduct thorough testing of the "Add to Cart" flow, including unit testing, integration testing, and end-to-end testing to identify and address bugs, edge cases, and performance issues.
* Collaborate with QA teams to perform regression testing, usability testing, and compatibility testing across different devices and browsers.

## terms & definitions

### custom element
* a custom element attaches shadow DOM to itself, encapsulating its DOM/CSS:
* Shadow DOM is local to the component and defines its internal structure, scoped CSS, and encapsulates your implementation details.
* Shadow DOM composes different DOM trees together using the <slot> element. Slots are placeholders inside your component that users can fill with their own markup
  Hands down the most useful feature of shadow DOM is scoped CSS:
* CSS selectors from the outer page don't apply inside your component.
* Styles defined inside don't bleed out. They're scoped to the host element.
* Web components can style themselves too, by using the :host selector.

`shadow dom`
* Shadow DOM enables you to attach a DOM tree to an element, and have the internals of this tree hidden from JavaScript and CSS running in the page.
There are some bits of shadow DOM terminology to be aware of:

* Shadow host: The regular DOM node that the shadow DOM is attached to.
* Shadow tree: The DOM tree inside the shadow DOM.
* Shadow boundary: the place where the shadow DOM ends, and the regular DOM begins.
* Shadow root: The root node of the shadow tree.

### Babel

Babel is a popular `JavaScript compiler` that allows developers to write code using the latest ECMAScript (ES) syntax and features while ensuring compatibility with older browsers and environments. It is primarily used for `transpiling modern JavaScript code into a backward-compatible version` that can run on a wide range of browsers and platforms.

*  install Babel and its necessary packages as development dependencies in your React project. You typically need `@babel/core`, `@babel/preset-env`, `@babel/preset-react`, and any other plugins or presets you plan to use.
* Create a Babel configuration file named .babelrc in the root directory of your project. This file specifies the presets, plugins, and other settings for Babel

```jsx
{
  "presets": [
    "@babel/preset-env",
    "@babel/preset-react"
  ]
}

```
* For Webpack, you'll need to add babel-loader to your Webpack configuration to process JavaScript files through Babel. Install babel-loader as a development dependency

### Lint

* Linting in a React project involves using a linting tool to analyze your code for potential errors, stylistic issues, and adherence to coding standards
* `npm install --save-dev eslint`
* `npx eslint --init` Run the following command in your project directory to create the initial .eslintrc file
* Make sure to add any installed plugins or presets to your .eslintrc configuration file under the plugins and extends sections.
* npx eslint .
* Replace . with the path to the files or directories you want to lint. ESLint will output any linting errors, warnings, or suggestions based on your configuration.

### webpack
* webpack is a static module bundler for modern JavaScript applications. When webpack processes your application, it internally builds a [dependency graph](https://webpack.js.org/concepts/dependency-graph/) from one or more entry points and then combines every module your project needs into one or more bundles, which are static assets to serve your content from.

* [Entry](https://webpack.js.org/concepts/#entry) - An entry point indicates which module webpack should use to begin building out its internal [dependency graph](https://webpack.js.org/concepts/dependency-graph/)
* [Output](https://webpack.js.org/concepts/#output) - The output property tells webpack where to emit the bundles it creates and how to name these files
* [Loaders](https://webpack.js.org/concepts/#loaders) - webpack only understands JavaScript and JSON files. Loaders allow webpack to process other types of files and convert them into valid [modules](https://webpack.js.org/concepts/modules) that can be consumed by your application and added to the dependency graph.
* [Plugins](https://webpack.js.org/concepts/#plugins) - While loaders are used to transform certain types of modules, plugins can be leveraged to perform a wider range of tasks like bundle optimization, asset management and injection of environment variables.
* [Mode](https://webpack.js.org/concepts/#mode) - By setting the mode parameter to either development, production or none, you can enable webpack's built-in optimizations that correspond to each environme

`Types of modules uses`
* An [ES2015 import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import) statement
* A [CommonJS](https://wiki.commonjs.org/wiki/Modules/1.1) require() statement
* An [AMD](https://github.com/amdjs/amdjs-api/blob/master/AMD.md) define and require statement
* An [@import statement](https://developer.mozilla.org/en-US/docs/Web/CSS/@import) inside of a css/sass/less file.

### Module Federation - Micro front end
* Multiple separate builds should form a single application. These separate builds act like containers and can expose and consume code between builds, creating a single, unified application.

* This is often known as Micro-Frontends, but is not limited to that.
### Hot Module replacement

Hot Module Replacement (HMR) exchanges, adds, or removes [modules](https://webpack.js.org/concepts/modules/) while an application is running, without a full reload. This can significantly speed up development in a few ways:

## vite

Vite [pre-bundles dependencies](https://vitejs.dev/guide/dep-pre-bundling.html) using [esbuild](https://esbuild.github.io/). esbuild is written in Go and pre-bundles dependencies 10-100x faster than JavaScript-based bundlers