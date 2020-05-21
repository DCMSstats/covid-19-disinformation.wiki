To access reddit you will need,

1. Client ID & Client Secret:These two values are needed to access Reddit’s API as a script application ).

2. User Agent:	A user agent is a unique identifier that helps Reddit determine the source of network requests

You may choose to provide these by passing in three keyword arguments when calling the initializer of the Reddit class: client_id, client_secret, user_agent.

```python
import praw

reddit = praw.Reddit(client_id="my client id",
                     client_secret="my client secret",
                     user_agent="my user agent")
```

This method exposes the Authentication keys publicly as they are included in the GitHub code. 

Authentication can also be provide din an `praw.ini` configuration file. To run the code you will need to provide this. You can obtain this by talking to a member of the team involved in this project. Alternatively you can provide your own authentication. TO provide your own then look at the [reddit documentation](Reddit’s API wiki page).

If you have been given the `praw.ini` file then you need to place this file either:
* In the current working directory
* In the launching user’s config directory

The second option is the prefered method but either will work. The second method will vary depending on wehat system you run, Windows, OSC or Linux. See [PRAW Documentation](https://praw.readthedocs.io/en/latest/getting_started/configuration/prawini.html) for guidance for your system.







