***[This page is maintained for legacy support, and only applies for programs on version 1.x.x. For the latest instructions, return to the homepage.](https://github.com/cam-rod/XKCDAltTextBot/wiki)***

***

This page will give you the main changes required to run the bot.

## Preparing your Dev Area

*The following instructions are intended for development on Windows.*

You will need to install [Python](https://www.python.org/), [Git](https://git-scm.com/), and [Pipenv](https://pipenv.readthedocs.io/en/latest/) to modify your bot. You will also need access to your account's environmental variables and the command line. 

**Steps:**

* [Setup Git](https://git-scm.com/book/en/v2). 
* Create a folder suitable for development, open the command line and clone the source code with ```git clone https://github.com/cam-rod/XKCDAltTextBot.git```. 
* Install the dependencies by running ```pipenv install```.

You should read the [Git Pro book](https://git-scm.com/book/en/v2), it's an excellent guide for getting started with Git.

## Getting ready on Twitter

You will need to prepare a Twitter account for this bot by becoming a developer. Once your [create your account](https://twitter.com), go to <dev.twitter.com> and apply for a developer account by following the instructions. *You do not need to fill in the following: Callback URLs, Terms of Service URL, Privacy Policy URL.* Take note of the handle of your Twitter account, and the name of the developer app; you will need these later. Also take note of the account you would like to target.

Once your account is setup, navigate to [the Apps page](https://developer.twitter.com/en/apps) and open ```Details```. Under the Permissions tab, click ```Edit``` and change *Access permission* to **Read and write** and save. Finally, switch to the Keys and Tokens tab, and ```Regenerate/Generate``` your *Consumer API keys* and *Access token & access token secret*.

## Saving your keys and tokens

It's not recommended to save your API keys and access tokens directly into your file for security reasons, so you will keep them in your environmental variables. Using [this guide](https://java.com/en/download/help/path.xml), you will save your keys and tokens here as the ```Variable value```. Remember the ```Variable name``` in this specific order: ```API_KEY```, ```API_SECRET_KEY```, ```ACCESS_TOKEN```, ```ACCESS_SECRET_TOKEN```. (This is tedious, but you'll see why next.)

## Modifying the program

In order to make the program work for your account, you will need to make the following changes. The indicated lines are accurate as of [version 1.9.0](https://github.com/cam-rod/XKCDAltTextBot/releases/tag/1.9.0). The following is the format of how to make changes:

* [ ] **The element to change**: ```CHANGE``` (how it will be displayed in code examples)
  * [ ] *Line number:* ```code CHANGE code code```

**These are the changes to be made:**

* [ ] **Your Twitter account:** ```MYHANDLE```
  * [ ] *Line 25:* ```alt_payload = {'q': 'from:MYHANDLE', 'result_type': 'recent', 'count': '10'}```
* [ ] **Your Twitter developer app:** ```MYAPPNAME```
  * [ ] *Line 26:* ```comic_payload = {'q': 'from:TARGETTWITTER', 'result_type': 'recent', 'count': '1'}```
* [ ] **Environmental variable names:** ```APIKEY```, ```APISECRET```, ```ACCESSTOKEN```, ```ACCESSSECRET``` (in the order designated earlier)
  * [ ] *Lines 147-150:*
```python
key = [os.environ.get('APIKEY', None),
       os.environ.get('APISECRETKEY', None),
       os.environ.get('ACCESSTOKEN', None),
       os.environ.get('ACCESSSECRET', None)]
```

These are the bare minimum changes required to get your bot to target another account. However, it likely won't work due to the layout of the other account's Tweets, or of the website it accesses. The steps to fix this will be in the next section.

[← Building your Own Bot](https://github.com/cam-rod/XKCDAltTextBot/wiki/Building-your-own-Bot) **//** [Different Websites →](https://github.com/cam-rod/XKCDAltTextBot/wiki/Different-Websites)