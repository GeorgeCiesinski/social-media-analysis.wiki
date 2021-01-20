Social-media-analysis requires several components in order to perform its function:

# 1. Web Scraper

* Package containing several modules
* Will contain modules written to communicate with the Reddit and Twitter APIs
* Requests which website to scrape, and the post number/link, and a limit of comments to collect data from
* Returns a dict containing the post number and data, and comment number and data for each comment we scrape

# 2. Sentiment Analysis

* This will be a module that accepts text input, evaluates it, and returns sentiment analysis data. 
* Will use one of several different sentiment analysis libraries available on PyPi or the Anaconda package manager

# 3. Database or ORM

* This will be a package containing one or more modules
* The purpose of this will be to automatically create and populate tables containing the raw text, identification data such as post number, and sentiment analysis data of the main post, and each reply
* Contains methods which return data for later use by the data visualization module

# 4. Main Module

* This module will act as a control module. It will request a few pieces of information, such as whether to use the Reddit or Twitter API, and to enter the post link or post number. 
* Automatically calls the correct API to collect the data from Reddit or Twitter
* Sends data to the sentiment analysis module to evaluate the post & comments
* Sends the data to the Database/ORM for storage

# 5. Data Visualization

* This module will contain several methods which visualize the data differently depending on what is required
* Will communicate with the database and request post/comment data. It will then draw the data in a way that can be easily understood
