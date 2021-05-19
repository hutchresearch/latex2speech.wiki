Make sure to specify which files in our project do which thing. **I WILL FINISH THIS BEFORE THE MEETING TOMORROOZ** -- tHE tAI

# Web Application

The Web Application module is what the user will use to interact with our Tex2Speech application. Its function is to allow users to upload LaTeX (.tex) files and/or Bibliography (.bib) files, allow the user to configure basic pronunciation settings, feed the files to TexParser, and facilitate Amazon Web Service usage, and finally display to the user a download page, in which they can download the resulting audio to their files. The application itself is built using the Flask Web Framework which is a lightweight Python framework for building web applications.

## Glossary

**Speech Synthesis Markup Language (SSML):** XML based markup language for speech synthesis applications.

**Amazon Web Services (AWS):** Provides users with access to cloud computing platforms, APIs to use, and more. This team uses AWS since we decided to use Amazon Polly as our speech synthesizer which renders Speech Synthesis Markup-Langauge (SSML) format.

**Elastic Beanstalk:** Elastic Beanstalk is a service for deploying applications. It creates everything such as load balancing, scaling groups, security groups, etc for hosting your application on the cloud.

**Amazon Polly:** AWS's speech synthesizer, converts text into spoken audio. Supports SSML tags which allow the user to customize their pronunciation.

**S3 Bucket (S3):** Simple Storage Service, this must be used with Amazon Polly since the function we call to synthesize our marked-up files will dump the outputting audio file into an S3 bucket.

## Web Application Architecture & Flow

The general flow of the Web Application Architecture:

![Web Application Architecture](https://github.com/hutchresearch/latex2speech/blob/main/tex2speech/Documentation/)

Walking through the diagram, the user will interact with our web application that is being hosted with AWS Elastic Beanstalk. When the user uploads their necessary documents for conversion, they have the option to configure specific pronunciation.  This will be discussed in greater detail in another portion of this wiki, in short, the configuration allows the user to customize how their document is read. For example, a user can change the voice of who is reading their document, or they can choose how bold tags in LaTeX are spoken (with emphasis or an increased rate, etc).

When the user submits their documents and configuration choices (they can leave the configuration choices empty if they choose), the files get served off to some functionality in the backend that will sort the files, change the configurations (based on the user's choices if any were specified), and then feed the files to [TexParser](https://github.com/hutchresearch/latex2speech/wiki/TexParser). TexParser will output the corresponding marked-up files in SSML. The web application will take these files and then feed them to Amazon Polly, which is our speech synthesizer. Amazon Polly will send the outputting audio files into an S3 bucket for storage and will create a temporary pre-signed URL. The web application will direct the user to the download page, so the user can temporarily access the S3 bucket and grab their audio file using the pre-signed URL.

## Files

**application.py:** This is the main file that runs our Flask application, you can run this file by typing `python3 application.py` if all dependencies have been imported.

**index.html:** `application.py` calls this HTML file and renders it for the user. In the `application.py` file we dynamically add arrays of information and feed it into the `index.html` file. This is for the configuration choices for the user. On the `index.html` page, users are able to add LaTeX (.tex) files, Bibliography (.bib) files, Zip (.zip) files, and Tar (.tar.gz) files. After uploading the files, and adding in the configurations (optional), we handle the upload. There are functions that separate each file into separate arrays. 

In **application.py** we facilitate and separate out each file. Add main LaTeX files into one array. (We classify a `main` LaTeX file if it has `\begin{document}` and `\end{document}`, input files (we classify input files as a .tex file that does not have `\begin{document}` and `\end{document}), add bib files into a bib array, and then traverse all zip/tar files that were uploaded to find corresponding main files, input files, or bib files and add them to their corresponding arrays.

**aws_polly_render.py:** After all the files were facilitated in their separate arrays, aws_polly_render will format all the files into