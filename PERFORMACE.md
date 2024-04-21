## Performance story

### Client side
* `Initial Assessment and Benchmarking:` Start by mentioning the importance of conducting an initial assessment of the application's current performance using tools like Lighthouse, PageSpeed Insights, or WebPageTest, Crux.
* benchmark key performance metrics such as `load time`, `time to interactive`, `first contentful paint`, and `overall page size`.
* `core web vitals`:'LCP, INP, CLS`, Loading, interactivity, stability
* elements affect LCP : `image`, `block` , `video`, `background-image`
* improve LCP : `responsive images`, `compress`, `WebP`, `image cdn`, `server-push` - push critical content by server, `http2`
* Improve CLS - `width, height`, `skeleton pattern`, `reserved space for banners & dynamic content` `aspect-ratio` for images, use low resolution placeholder images till it loads
* optimizing code, such as `minification`, `compression`, and `tree shaking` to reduce file sizes and improve load times.
* `code splitting` and `bundling` strategies using tools like `Webpack` to reduce initial load times
* `Webpack, Rollup`: Bundlers to optimize and bundle JavaScript, CSS, and assets for production.
* `Code splitting`: Technique to split the code into smaller chunks and load them on demand, improving initial load times.
* `Service Workers`: Utilized for caching assets and enabling offline functionality.
* Remove unused css `purgeCSSPlugin`
*  Highlight the importance of `optimizing images` and other media assets using formats like `WebP`, `lazy loading`, and `responsive image` techniques.
* `optimize images and media`- WebP, lazy load,` src-set`, `size`s, compress, `loading='lazy'`,` react-lazy-load-image-component`, placeholder image, blur
* `Image optimization tools`: Tools like ImageMagick, Squoosh, or services like Cloudinary for optimizing images to reduce file size without compromising quality.
*  Explain how `optimizing the critical rendering path` by `minimizing render-blocking resources`, leveraging `browser caching`
* inlining `critical CSS` and `deferring non-critical CSS and JavaScript` to `prioritize above-the-fold content` and reduce render-blocking.
* `Virtualize large lists`
* Performance hooks in React
* Server side rendering - Next.js
* `Preload` critical resources (e.g., above-the-fold content, essential scripts) and `prefetch` related resources (e.g., next page content, linked assets) to proactively load content and reduce perceived latency.

### Server side
*  Intermediate proxy servers or `content delivery networks (CDNs)` can cache resources on behalf of clients. These caches are `closer to the user's location`, reducing latency and server load.
* `Server-Side Cache`: Web servers can cache dynamic content or API responses to serve subsequent requests more quickly. Caching mechanisms like Memcached, `Redis`, or built-in server caching tools (e.g., NGINX caching) are used for this purpose.
* HTTP headers such as `Cache-Control` are used to control caching behavior. They specify directives like `max-age`, `no-cache`, `no-store`, `public`, `private`, and `must-revalidate` to instruct browsers and proxies on how to cache and handle cached content.
* Cached content needs to be invalidated or refreshed periodically to ensure that users receive updated information. Techniques like `cache expiration` (`setting max-age or expires headers`), cache busting (using unique query parameters or versioning), and manual cache purging are used for `cache invalidation.`
* optimizing network requests by reducing the number of HTTP requests, using `HTTP/2 for multiplexing` and `server push`, and implementing resource hints like `preload` and `prefetch`.
* server-side optimizations such as caching, CDN (Content Delivery Network) utilization, and Gzip compression to improve response times and reduce latency.
* Implement `load balancing` to `distribute incoming traffic across multiple servers` and improve application scalability. Use horizontal scaling (adding more servers) and vertical scaling (increasing server resources) to handle increased load.
* Enable compression (e.g., gzip, Brotli) for text-based assets like HTML, CSS, JavaScript, and JSON to reduce file sizes and improve transfer speeds
