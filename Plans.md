Webservices:
* 1 Crawler Manager Service
* * tells crawlers which images/hashtags to fetch or update
* * feeded by crawler (or other) whats new or needs to be crawled
* * * RequestForUpdate(imageId)
* n Crawler Service
* n User Interface Server
* * Sends queries against the Database and returns the h-tags
* n Database Server
* * Handles database requests by user interfaces and crawlsers
* Application