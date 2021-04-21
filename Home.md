# Technical Overview
In order to determine which commands are most common, we analyzed thousands of documents with the [Top LaTeX Commands module](https://github.com/hutchresearch/latex2speech/wiki/Top-LaTeX-Commands)  
LaTeX is parsed by the [TexParser module](https://github.com/hutchresearch/latex2speech/wiki/TexParser)  
Math mode content is made ready for text-to-speech by the [MathModeToSSML module]()  

Once LaTeX has been converted to human-readable text and marked up with SSML, [AWS Polly](https://aws.amazon.com/polly/) is used to generate spoken audio.
