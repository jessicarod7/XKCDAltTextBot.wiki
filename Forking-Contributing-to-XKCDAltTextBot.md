This is the section for modifying and adding to the source code of the project, for personal use and public improvement.

## Forks

Feel free to fork this project and modify it for your own Twitter bot. This software is made available for unlimited modification and redistribution under the MIT License, provided that original attribution remains. The full text of the license can be found [here](https://github.com/cam-rod/XKCDAltTextBot/blob/master/LICENSE).

## Contributing

If you want to contribute to the project, open a pull request with your branch. If your changes modify the core function of the bot, you will need to ensure that it continues to work as expected. Working as expected is defined by the following requirements:

**Regular operation:**
* [ ] The bot successfully retrieves API keys from environmental variables and constructs the OAuth header necessary for Twitter API requests.
* [ ] The bot successfully searches for the last applicable Tweet from itself, and from the target account, iterating through results as necessary. *The accounts should not be modified for pull requests to this source code.*
  * [ ] If no Tweet is found, the bot sleeps for no less than 15 seconds.
* [ ] The bot extracts the correct website from the tweet, retrieves the HTML raw code, and converts to a usable Python format. (This requires the use of Requests and BeautifulSoup.)
* [ ] The bot locates the alt/title text, constructs a Tweet body, and determines the number of Tweets necessary.
  * [ ] If one Tweet is necessary, the bot posts one Tweet as a reply to the target account.
  * [ ] If multiple Tweets are necessary, the bot posts multiple Tweets as replies to each other and the target account.

**HTML/Twitter API Error Handling:**

**Bot Crash Handling:**

Make sure your bot handles everything as above, to reduce efforts needed to integrate updates.