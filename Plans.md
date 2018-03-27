Webservices:
* 1 Application (Crawler Manager / God Service)
  * tells crawlers which images/hashtags to fetch or update
  * checks the database what needs to be done
  * feeded by crawler (or other) whats new or needs to be crawled
* n Crawler Services
* n User Interface Servers
  * Sends queries against the Database and returns the h-tags