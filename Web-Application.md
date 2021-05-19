Make sure to specify which files in our project do which thing.

# Web Application

The Web Application module is what the user will use to interact with our Tex2Speech application. Its function is to allow users to upload LaTeX (.tex) files and/or Bibliography (.bib) files, allow the user to configure basic pronunciation settings, feed the files to TexParser, and facilitate Amazon Web Service usage, and finally display to the user a download page, in which they can download the resulting audio to their files. The application itself is built using the Flask Web Framework which is a lightweight Python framework for building web applications.

## Web Application Architecture & Flow

The general flow of the Web Application Architecture:

![Web Application Architecture](https://github.com/hutchresearch/latex2speech/blob/main/tex2speech/Documentation/)

Walking through the diagram, the user will interact with our web application that is being hosted with AWS Elastic Beanstalk. Elastic Beanstalk deploys and does all the heavy lifting (auto-scaling, security groups, etc) for hosting our application on the cloud. When the user uploads their necessary documents for conversion, they have the option to configure specific pronunciation.  This will be discussed in greater detail in another portion of this wiki, in short, the configuration allows the user to customize how their document is read. For example, a user can change the voice of who is reading their document, or they can choose how bold tags in LaTeX are spoken (with emphasis or an increased rate, etc).