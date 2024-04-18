# BASICS
## AMP
* Bloomreach CMS for backend content management.
* Front-end of the project is built using a combination of FreeMarker, React, and web components, redesign is aiming to make more of React components
* FreeMarker is used for server-side templating and how it integrates with the backend CMS.
* FreeMarker templates are processed on the server-side, where data from the backend CMS or other data sources is fetched and integrated into the templates.
* Use FreeMarker templates (*.ftl files) to create the basic structure of your web page or component on the server side.
* Insert placeholders or markers in the FreeMarker templates where React components will be rendered.
* Use FreeMarker to pass data from the server to your React components
* I've done performance optimization - improving CLS
* Fixed issue- flash of unstyled content
* Deployed newsroom branch of ameriprise
* Integrated progressive web app features

## OTHER EXPERIENCE

## TOOLS

### user engagementt, monitoring, accessibility, performance, security
## React components - examples
## Performance story
## Accessibility- story
## Security - story - secure checkout payment methods
## Design patterns
## Compare React & other Librarries
## REdux and other state management tools, Redux, React Query
## Typescript
## Add to cart, checkout, sameday delivery, search and other design concepts

## Behavioural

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