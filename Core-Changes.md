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

You will need to prepare a Twitter account for this bot by becoming a developer. Once your [create your account](https://twitter.com), go to <dev.twitter.com> and apply for a developer account by following the instructions. *You do not need to fill in the following: Callback URLs, Terms of Service URL, Privacy Policy URL.* Take note of the handle of your Twitter account, and the name of the developer app; you will need these later.

Once your account is setup, navigate to [the Apps page](https://developer.twitter.com/en/apps) and open ```Details```. Under the Permissions tab, click ```Edit``` and change *Access permission* to **Read and write** and save. Finally, switch to the Keys and Tokens tab, and ```Regenerate/Generate``` your *Consumer API keys* and *Access token & access token secret*.

## Saving your keys and tokens

It's not recommended to save your API keys and access tokens directly into your file for security reasons, so you will keep them in your environmental variables. Using [this guide](https://java.com/en/download/help/path.xml), you will save your keys and tokens here as the ```Variable value```. Remember the ```Variable name``` in this specific order: ```API_KEY```, ```API_SECRET_KEY```, ```ACCESS_TOKEN```, ```ACCESS_SECRET_TOKEN```. (This is tedious, but you'll see why next.)