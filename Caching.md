### Caching
* Caching is processing of storing copies of data in a temporary storage location to enable faster access to that data in future, called cache.
* Cache improves performance (faster page load times), reduces server load, minimizes database queries, enhances scalability and helps mitigate DDoS effects (by serving cached content instead of dynamic generation).

* **Types of Caching**

**Type** | **Description** | **Examples**
-- | -- | --
**Browser Cache** | Stores assets (HTML, CSS, JS, images) on the user's browser | Browser stores website assets locally
**Page Cache** | Stores full rendered HTML pages | WordPress page cache
**Object Cache** | Caches data objects from database queries | Redis, Memcached
**CDN Cache** | Content Delivery Network stores static and dynamic content in global CDN edge servers | Cloudflare, Akamai, AWS CloudFront
**Database Cache** | Speeds up query results by storing them temporarily | Redis, Memcached
**Application Cache** | Caching inside app code (e.g., Ehcache) | Local or distributed in-memory cache


* **Best practices for Caching**
* Cache static assets aggressively.
* Appropriate TTL (Time to Live):
   * Short TTL: For frequently changing data (e.g., stock prices, comments)
   * Long TTL: For rarely changing assets (e.g., logos, fonts)
* Use CDN Cache: Cache static and dynamic content closer to the user geographically.