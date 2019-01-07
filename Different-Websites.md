Once you have the main changes prepared, there are still a few changes that need to be made in order to get the bot working with another Twitter account and website.

## Setting up for a different Twitter account

The [@XKCDAltTextBot Twitter account](https://twitter.com/XKCDAltTextBot) is specifically designed to work with the standard output of the [@xkcdComic account](https://twitter.com/xkcdComic), and as a result may not work well with other Twitter accounts. For optimal performance, this bot works best on another bot that only posts, with links, automatically.

The XKCDAltTextBot account searches for the most recent Tweet, and then grabs the **first** link in the Tweet body and uses that to access the website. If the account you are following sends the link to the website *that you need* after 1 or more other links, make the following change on **line 233**:

```python
[body, num_tweets] = retrieve_text(original_tweet['entities']['urls'][X]['expanded_url'])
```

where ```X``` represents **one less** than the position of the required link.

***This page is under construction.***

[← Core Changes](https://github.com/cam-rod/XKCDAltTextBot/wiki/Core-Changes) **//** [Custom Features →](https://github.com/cam-rod/XKCDAltTextBot/wiki/Custom-Features)