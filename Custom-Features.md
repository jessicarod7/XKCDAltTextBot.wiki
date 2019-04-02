The following changes are not necessary to make, but can help you customize the bot to your preferences.

## Making the source code and Tweets your own

There are a number of references within the source code that are specific to XKCDAltTextBot. You can change these to apply to your scenario, but you must be consistent with the changes. **This includes any mention of a term as part of a variable.** For example, if ```app``` becomes ```newapp```, then ```app_payload``` becomes ```newapp_payload```.

**These are the changes to make:**

**Description of element to change** | **Original Reference** | **New Reference**
:-----------------------------------:|:----------------------:|:-----------------:
**Target account short reference** | ```comic``` | ```target```
**Target account handle** | ```xkcdComic``` | ```targetacc```
**Your account short reference** | ```alt``` | ```bot```
**Your account handle** | ```XKCDAltTextBot``` | ```botacc```

You can also make custom changes to the logs on lines 190, 194, 198, 206, and 243. You can modify the standard prefix and suffix of the Tweets on line 196.

You can increase the time limit for the oldest age of a Tweet that the bot will reply to on line 991.7.2: ```if time.mktime(datetime.datetime.utcnow().timetuple()) - tweet_time > INTEGER_HERE: # Cancel Tweet attempt```


Finally, you can rename the file itself (```xkcd_alt.py```) to make it more applicable to your bot. If you choose too do this, you must open the file ```Procfile``` and change ```worker: python xkcd_alt.py``` to ```worker: python BOT_PROGRAM.py```.

## Next Steps

Your bot is now ready to run! In the next section, you'll learn how to launch your bot on a platform.

[← Different Websites](https://github.com/cam-rod/XKCDAltTextBot/wiki/Different-Websites) **//** [Running your Bot →](https://github.com/cam-rod/XKCDAltTextBot/wiki/Running-your-Bot)