Webservices:
* 1 Application (Crawler Manager / God Service)
  * tells crawlers which images/hashtags to fetch or update
  * checks the database what needs to be done
  * feeded by crawler (or other) whats new or needs to be crawled
* 1 Work-Queue-Server (rabbitmq?)
* n Worker / Crawler Services
  * works on a queue and feeds its findings in the database
  * Can do initial full crawl, update database with new data or fetch certain data later
* n User Interface Servers
  * Sends queries against the Database and returns the h-tags

To Be Defined:
* User-Accounts
* Authentication
* Payment (bitcoins? :moneybag:)