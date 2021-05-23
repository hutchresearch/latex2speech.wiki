# Technical Overview
* In order to determine which commands are most common, we analyzed thousands of documents with the [Top LaTeX Commands module](https://github.com/hutchresearch/latex2speech/wiki/Top-LaTeX-Commands)  
* LaTeX is parsed by the [TexParser module](https://github.com/hutchresearch/latex2speech/wiki/TexParser)  
* Math mode content is made ready for text-to-speech by the [MathModeToSSML module]()  
* The [configuration system](https://github.com/hutchresearch/latex2speech/wiki/Configuration) allows the user to configure how certain aspects of the documents are spoken. Developers can also set defaults.  
* To ensure audio is comprehensible, we mark up text with [SSML](https://www.w3.org/TR/speech-synthesis/) before text-to-speech generation.  
* Once LaTeX has been converted to human-readable text and marked up with SSML, [AWS Polly](https://aws.amazon.com/polly/) is used to generate spoken audio.

**Opportunities for future development can be found in the wiki pages under **Future Work**. Please read these sections before starting your own development on this project.**