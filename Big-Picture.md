Whishlist:
* Website to upload an image, optionally pass one or more humanoid tags, chose a service to get tags for and retrieve them by the service in an chosable amount (e.g. 30 for instagram) ordered by success rate ot the tags.
  * Requires a mechanism to compare images to images on the given service so they can be classified (clarifai)
  * Requires a mechanism to grab images from a specific service with varying quality data for a single image
  * Requires a mechanism to compare the input image to the image in a database to find the best matching ones, order them by success and find the most overlaping humanoid tags on these images.
  * Database needs to be updated over time to get continiously improve predictions

Webservices:
* 1 Application (Crawler Manager / God Service)
  * tells crawlers which images/hashtags to fetch or update
  * checks the database what needs to be done
  * feeded by crawler (or other) whats new or needs to be crawled
  * stop working when the queue is full
    * define when the queue is full
* 1 Work-Queue-Server (rabbitmq?)
  * normally easier to write an own little service to handle the messages. other services tend to bring a huge configuration overhead
  * Microsoft Message Queue MSMQ, RabbitMQ, nats
* n Worker / Crawler Services
  * works on a queue and feeds its findings in the database
  * Can do initial full crawl, update database with new data or fetch certain data later
* n User Interface Servers
  * Sends queries against the Database and returns the h-tags

To Be Defined:
* User-Accounts
* Authentication
* Payment (bitcoins? :moneybag:)