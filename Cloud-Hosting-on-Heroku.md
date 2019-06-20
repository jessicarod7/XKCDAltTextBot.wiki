This guide is designed for hosting the bot on Heroku. Instructions will vary depending on platform, check your service's documentation for more details.

## Setting Up Heroku

Sign into your [Heroku account](https://id.heroku.com/login), and [create a new app](https://dashboard.heroku.com/new-app) with the name of your choice. 

---

**The below steps are for programs running 1.x.x. If you are using [version 2.0.0](https://github.com/cam-rod/XKCDAltTextBot/releases/tag/2.0.0) or higher, skip this section.**

Once your app is created, you will need to configure your environmental/config variables. To do so, follow these steps:

1. Using [this section](https://github.com/cam-rod/XKCDAltTextBot/wiki/Core-Changes#saving-your-keys-and-tokens), open up and view your environmental variables.
2. Open the Settings tab of your app.
3. Click _Reveal config vars_.
4. In the text box titled ```KEY```, enter the  title of your environmental/config variable, such as ```APIKEY```.
5. In the text box titled ```VALUE```, enter the value of your environmental/config variable. (This step is necessary as Heroku can't read it off your computer.)
6. Click _Add_.
7. Repeat steps 4-6 for each variable.

---

**Instructions for all users continue here.**

Next, install and sign into the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli).

## Deploying your Bot to Heroku

Firstly, you need to add Heroku's remote git server. Open the command line in the folder containing your bot, and run ```heroku git:remote -a yourappname```, where ```yourappname``` is the name of the app you chose on Heroku.

Next, you'll push your bot to Heroku. After committing any changes, run ```git push heroku master```. A series of messages will detail the upload and preparation of the app. A few special cases:

- If you need to push a different branch, use the command git push heroku mybranch:master```, where ```mybranch``` is the name of the branch you are pushing.
- If Heroku will not accept the version you are pushing (for example, an older version or due to a conflict), you can force Heroku to use it by running ```git push heroku master --force```, replacing ```master``` as necessary.

Finally, initiate the bot by running ```heroku ps:scale worker=1```. Now your Twitter bot is active!

## Log management (optional; recommended)

Heroku by itself does not offer any error alerts or log management, besides [some basic features](https://devcenter.heroku.com/articles/logging#log-retrieval). It is recommended you use a log retention service to receive notifications if your bot crashes. The standard pattern for log error messages from the bot is ```Entering log protection mode.```

If you ever need to shut down the bot, you can do this in the Heroku web interface or with the command ```heroku ps:scale worker=0```.

## Contributing

Your bot is now fully operational. If you'd like to contribute to the project, check out the next page.

[← Running Your Bot](https://github.com/cam-rod/XKCDAltTextBot/wiki/Running-Your-Bot) **//** [Forking and Contributing to XKCDAltTextBot →](https://github.com/cam-rod/XKCDAltTextBot/wiki/Forking-and-Contributing-to-XKCDAltTextBot)