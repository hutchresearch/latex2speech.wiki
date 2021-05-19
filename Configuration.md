In the Tex2Speech application, there is a file called `app_config.yaml`. This yaml file will be used to store configurations for how polly will render specific statements. For example, from the configuration file, a user could change the default voice by adding a different name that Amazon Polly supports.

The master configuration file is laid out as the following:
```
MATH_ERROR:
    DEFAULT:
        TYPE: Message
        MESSAGE: math didn’t render
        BREAK_TIME: 0.5s
    CONFIG:
        TYPE: None
        MESSAGE: None
        BREAK_TIME: None
```
In this example, this portion of the config file is used to configure how a math mode error should be supported. MATH_ERROR is the title, the DEFAULT tag will be looked at if CONFIG has not been filled out. Again, the application will look at the CONFIG tag, and if everything is None, then it will go to the default settings which will be displayed.

In the example above looking under DEFAULT, the TYPE is currently Message. You can also add TYPE to be None, Break, or Message. If the type is message, then the application will look at the MESSAGE tag, and render the text there, if the type is BREAK, it’ll add a break tag in the SSML code with the time specified.
```
VOICE_ID:
    DEFAULT: Joanna
    CONFIG: Brian
```
Another example above, since the application initially looks at the CONFIG tag, since it has a voice id as Brian, then Brian will be the voice instead of Joanna.

This configuration file is meant to be modular, and could potentially be used as a settings file for the application, where the user can specify their conditions. When the user specifies their conditions, the CONFIG tag information would be updated.

There are configurations that require an updated XML file. For example, a configuration for tags that make bold tags in the YAML configuration file is as follows:
```
BOLD:
    DEFAULT:
        TYPE: emphasis
        EMPHASIS: strong
        PROSODY:
            RATE: medium
            RATE: medium
            VOLUME: default
    CONFIG:
        TYPE: None
        EMPHASIS: None
        PROSODY:
            RATE: None
            PITCH: None
            VOLUME: None
```
There are two types for this, emphasis or prosody. With emphasis at level strong, we would want the XML file to change for all bold types with \<emphasis level = “strong”\> and same with prosody. Looking into the modify_xml.py file, we use an XML parser to update information. In the XML, each tag has an attribute called “family.” You want to enter a unique name in the family that associates it, so for example with BOLD, I went to \\textbf, \\emph, etc and put family = “bold” since they are all of the same family. I then put a tag called \<modifiable\> \</modifiable\> where I want the tags to be around. In the modify_xml.py file, I look for all tags that have the attribute family to the one specified, and update the modifiable tag with what is stated by the YAML file, a temporary XML file will be created with the changes, and will be deleted at the end of run time.
