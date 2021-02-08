# Reddit

For Reddit, we will use the Praw API (see [documentation](https://praw.readthedocs.io/en/latest/)) to extract the data. 

[This page](https://praw.readthedocs.io/en/latest/tutorials/comments.html) describes extracting comments to perform keyword or phrase analysis.

The Reddit API allows you to extract the `comment forest` which the previously linked page describes as a list of top-level comments, each of which contains a `comment forest` of replies. As this can reach thousands of comments and can overwhelm our database, I recommend only collecting data from top-level comments. 

## Required functions

### 1. Extract post data

* Extracts the post identifier, post title, and body containing text. Returns this in a dict.

### 2. Extract post comment data

* Iterates through the top-level comments and extracts the comment identifier, and body containing text. Returns this in a list of dicts:

```
[
    {
        'comment_id': '12345',
        'comment_text': 'This is the comment text.'
    },
    {
        'comment_id': '54321',
        'comment_text': 'This is another comment.'
    },
]
```

### 3. Check post type

* Ensures that the post is a text post, and not image/video/other
* This function will be used to check whether it is a text post or other so that we don't try to extract text data for a video/photo/link. 

# Twitter (TBA)

At this time, we have not received access to a Twitter developer account so do not have a way to scrape Twitter data yet. 
