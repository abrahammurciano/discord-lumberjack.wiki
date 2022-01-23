# Installation

You can install this module with the following command:

```
pip install discord-lumberjack
```

# Setting Up Logging

In order to use this package to send your logs to Discord, we must set up the `logging` module to work with `discord_lumberjack`. All the following code snippets should go towards the beginning of your program.

## Importing

First, we should import all the necessary modules and classes. You may not need all of the following; it depends on your use case. Here I imported all the classes you might need for completeness.

```py
import logging
from discord_lumberjack.handlers import DiscordWebhookHandler, DiscordChannelHandler, DiscordDMHandler
from discord_lumberjack.message_creators import BasicMessageCreator, EmbedMessageCreator
```

## Getting the logger objects

Then you should get a logger specifically for your application. I usually do something like this at the top of the main file. This will get a logger which will be a parent logger of all other loggers within your application. This is the one we will set up, and all other loggers (if any) will "inherit" the setup from this parent logger.

```py
logger = logging.getLogger("your_program_name") # This will be the parent logger which we'll set up.
```

And then something like this at the top of any other file that logs things. This will get a logger which is a child logger of the logger we got in the main file. It will inherit any setup which we do to the parent logger, so we don't need to set up every single logger in every single file, nor do we need to pass loggers around from file to file.

```py
logger = logging.getLogger(f"your_program_name.{__name__}") # This is a child logger. It needs no further setup
```

## Configuring your application's main logger

In your main file, after you get your logger, we should configure it to use whichever handlers we want.

### Setting the log level

You'll typically want to set the logger's level. By default it inherits the level `logging.WARNING` from the root logger, but if you want to change it you may do so like this.

```py
logger.setLevel(logging.DEBUG) # Set whichever level you want
```

### Adding handlers

Now we can add handlers to our logger. Each handler can also have its own log level specified as well.

TODO: Continue here...