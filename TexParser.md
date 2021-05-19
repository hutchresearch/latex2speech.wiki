The TexParser module is the heart of this project. Its function is similar to a LaTeX to pdf compiler, except that its goal is to parse LaTeX into a stream of text, marked up with SSML, for use in text-to-speech generation.

## Storing Supported LaTeX Commands

We designed a system that was both robust and flexible enough to effectively cover many possible conversion scenarios, while still being feasible to implement. An external XML file is used to actually specify how every command, environment, and command within an environment should be said via SSML. To use this XML file, we decided on creating a MVC design that used an intermediate database to handle all parsing of the XML file. This is not only done to separate code and leave flexibility to change the database implementation, but the conversion database also creates all the SSMLElement objects that are used to create the SSMLElement tree.

Creating an intermediate SSMLElement tree from our own proprietary objects was a decision made for the following reasons:

1. Both the LaTeX that the parser will reference and the eventual desired output will be in the form of trees (accomplished with TexSoup for the LaTeX and python&#39;s ElementTree package for the output XML).
2. More advanced resolution of nested elements requires us to create our own tree structure to manually decide how to resolve each nested element.
3. It allows us to decide what common SSML elements we&#39;ll have to support
4. Creating our own classes allows us flexibility to design classes for solving implementation specific problems as they arise.

SSMLElements were designed with their eventual final form as a python ElementTree in mind, the most significant consequence of which is the headText and tailText attributes. This has a 1 to 1 correspondence with how the ElementTree package stores text within/after a XML node, and so makes it easier for us to convert each node to an XML node afterward. The structure of the classes used in the SSMLElement tree are noted in this [UML Diagram](https://drive.google.com/file/d/13Mo2lIcMQ8HWOBzBVdM_ZZ1w5mYrIlI1/view?usp=sharing).

### Pronunciation XML Structure

Under the root LaTeX node there can be either \<cmd\> or \<env\> tags. The corresponding name must be specified as an attribute. Inside the cmd nodes any SSML elements can be used, along with the tags \<text\> or \<arg\>. Inside env nodes there are two separator tags called \<says\> and \<defines\>, where \<says\> defines how the environment will be read out and \<defines\> defines (or redefines) commands within the specific environment. Within the \<says\> tag, a \<content\> tag must be used to denote the relative position of the environments contents.

Sample
```
\<latex\>  
\<cmd name="foo"\>  
    asdf  
    \<prosody strength="strong"\>  
        more text  
        \<arg num="2"/\>  
    \</prosody\>  
    \<arg num="1"\>  
\</cmd\>  
\<env name="bar"\>  
    \<says\>  
        \<break time="3ms"/\>  
        qwerty  
        \<content/\>  
        \<arg num="3"\>  
    \</says\>  
    \<defines\>  
        \<cmd name="baz"\>  
            buz  
        \</cmd\>  
    \</defines\>  
\</env\>  
\</latex\>  
```
From the following LaTeX…  
```
\\foo{a}{b}  
\\begin{bar}{c}{d}{e}  
    I’m just some text  
    \\baz  
\\end{bar}
```
… the parser should generate…  

\<speak\>  
asdf  
\<prosody strength="strong"\>  
b  
\</prosody\>  
a  
\<break time=”3ms”/\>  
qwerty  
I’m just some text  
buz  
e  
\</speak\>

## Sub-Story 2: As a researcher I want to have tables read aloud when first referenced so I can have proper context for data in paper&#39;s I&#39;m listening to.

### Design

To address this user story, while the parser is traversing each node and we find a \begin{table} or \begin{tabular} command, we set a boolean to true, which will be caught at the next non environment/command look up. When this boolean is found to be true, we call several functions that look inside of the given input string and parse the table elements into a listenable SSML formatted text.

The input is barsed by splitting the contents of the table by the &amp; delimiter. This is because in every table in LaTeX, the &amp; delimiter is used to signal the next column. The input is each row in the table columns. At the start of the table, it will be read as &quot;Begin Table&quot; and at the end of the table, it will be read as &quot;End Table.&quot; Throughout each new row, it will state &quot;New Row&quot; and at each value it will specify which column. Extra information such as title or caption will be read aloud through the pronunciation.xml file.

### Issues/Refactoring

There may be a more efficient way of using the XML file to read out the contents of the file, however since the contents of the table are not commands, environments, or specific SSML tags they won&#39;t be checked. To go about this way, would require additional work in regards to XML and creating a flag using one of the tag elements for finding tables.

Major tables that include images or multiple rows with different columns sometimes do not render properly. This will need to be expanded upon on the table.

## Sub-Story 3: As a researcher I want to have embedded citations be read aloud where they occur in the text so I can have proper context for sources referenced by the paper.

### Description

There are two different ways bibliographies can be used within LaTeX documents. There are embedded bibliographies where there are commands such as \bibitems and \textit values. Then there are .bib files that are separate files which can be uploaded through the web application. Whether it&#39;s an internal or external bibliography, it must be read so our users can figure out what documents are being referenced throughout listening to their audio.

### Design

For internal bibliographies, using the pronunciation.xml file, we add commands for getting the bibliographies to be read aloud. For external bibliographies, we concatenate the bibliography file with the main file that it corresponds with. We do this by looking for the \bibliography tag in the main LaTeX file, then look inside the argument and compare if it is the name of the .bib file. If a match is successful, we call a function that uses pybtex (python package) that will parse out the .bib file. The contents in this file we will concatenate to the end of the main .tex file then feed the overall file to the Tex parser. If a bibliography file was not found, then we print that no bibliography file was found so the user will know why there wasn&#39;t a reference section in their audio output.

## Sub-Story 4: As a Tex2Speech service provider, I want to have all common macro definitions be read as the contents they contain, not the macro itself so users can listen to papers as they would be displayed by LaTeX.

### Description

For this user story, macros are typically in reference to either newcommand, renewcommand, newenvironment or renewenvironment. According to our survey of many real papers, def is a popular alternative as well, and so should be supported. Since LaTeX only expands these macros within the compiler itself, we need to emulate this behavior in Tex2Speech.

The design needs to take many peculiarities of the new\*, renew\* blank into account. First, since one command can be redefined multiple times, we have to keep track of where these definitions are made and reference the correct one when expanding an instance of a macro. Next, if a macro will expand into a previously defined macro, the macro it expands into should be expanded itself, as this is the behavior LaTeX employs. Finally, all macros can take an optional number of arguments, some possibly default, so behavior must be encoded for parsing these and inserting the arguments in the proper places.

### Design

To take these considerations into account, we first need to traverse the document finding all the macro definitions before any macro expansion can take place. This separation will make the expansion easier to write, but necessitates some kind of data structure to hold information of macros seen so far. This naturally leads to the creation of a Macro class with subclasses for command macros and environment macros. There is no need to differentiate between new\* and renew\* since we don&#39;t know if commands already exist from some other package and there&#39;s no need to enforce unnecessary semantics.

Each macro class will need to take in its constructor its definition in the form of a TexSoup node and all the macros previously created. Using this information, we can expand the contents of the macros using the previous macros, and then store all the necessary information for the macro to provide expansions itself. This will include the definition&#39;s relative position in the document as we&#39;ll have to reference that when expanding given instances of macros.

From here, all we have to do is go through the document once more looking for every invocation of the current set of macros and expand it according to the correct definition. If the macros are stored in a dictionary with their name mapping to a list of definitions in their document defined order, it is fairly straightforward to find the correct definition and apply the expansion. That expansion will be inserted into the document, and we&#39;ll proceed forward.

## Sub-Story 5: As a researcher I want to have embedded bibliographies and my uploaded .bib files be converted into spoken audio so I can have proper references to other documentation and sources.

### Description

There are two different ways bibliographies can be used within LaTeX documents. There are embedded bibliographies where there are commands such as \bibitems and \textit values. Then there are .bib files that are separate files which can be uploaded through the web application. Whether it&#39;s an internal or external bibliography, it must be read so our users can figure out what documents are being referenced throughout listening to their audio.

### Design

For internal bibliographies, using the pronunciation.xml file, we add commands for getting the bibliographies to be read aloud. For external bibliographies, we concatenate the bibliography file with the main file that it corresponds with. We do this by looking for the \bibliography tag in the main LaTeX file, then look inside the argument and compare if it is the name of the .bib file. If a match is successful, we call a function that uses pybtex (python package) that will parse out the .bib file. The contents in this file we will concatenate to the end of the main .tex file then feed the overall file to the Tex parser. If a bibliography file was not found, then we print that no bibliography file was found so the user will know why there wasn&#39;t a reference section in their audio output.

## Sub-Story 6: As a researcher I want multi-file LaTeX projects to be rendered as a single audio file so I can listen to more complex and involved papers.

### Description

For some LaTeX projects, users are able to use \input or \include tags to embed extra files. These extra files are separate .tex files that need to be incorporated into the main tex file. Users will be able to upload a single main.tex file, and that main.tex file could potentially have \input or \include which opens up other .tex files and reads them in that place before continuing on. Include or input files may not include a main .tex file, and when found another \input or \include in that file it will open up the next file until exiting out each file back to the main.tex file.

### Design

To solve this issue, currently we have three separate buttons that users will be able to upload their files. One being the main LaTeX file, incorporating .bib files, and input files. This is so we have the list of main files initially. Opening up these main files, we read the file until there is an \input or \include command found. If found, we open up the potential file (if it exists) and add the contents of that file into the main file. Once this has been finished, we feed the full file to our conversion parser, which results into one audio that contains the full tex document with its extra input or include files.

## Sub-Story 7: As a researcher I want basic math equations converted to English so I can comprehend them when read aloud.

### Low Fi Mockup

Each sympy object supported by sympytossml is represented by an entry in sympy\_funcs.xml.

The tag of this entry must be the name of the sympy class, which can be found on docs.sympy.org.

The program will use this entry to parse through the function in a linear fashion.

It parses through the XML tags and the args array of the Sympy class in parallel, so the first instance of \&lt;arg /\&gt; in the XML element is always the first argument in the Sympy args array, unless it is after a \&lt;repeat /\&gt; tag.

Sample XML

\&lt;text\&gt; - Anything inside this tag will be appended to the final string in its entirety. There should be no spaces before or after the text

\&lt;arg /\&gt; - An argument from the sympy function.

\&lt;subarg /\&gt; - An argument from a subarray within the sympy function&#39;s main arg array. See Sum for an example.

\&lt;repeat /\&gt; - Sets the repeat point. If this tag is present, when the parser reaches the last XML element, it will loop back here until the end of the Sympy args array is reached.

\&lt;end /\&gt; - Ends the current expression, even if there are arguments remaining.

Example:

\&lt;Add\&gt; Name of sympy class that represents addition

\&lt;arg /\&gt;

\&lt;repeat /\&gt; Allows an arbitrary number of arguments.

Everything below this tag will be repeated

until there are no more args

\&lt;text\&gt;plus\&lt;/text\&gt; No spaces before or after &#39;plus&#39;

\&lt;arg /\&gt;

\&lt;/Add\&gt;

### Design

When the main LaTeX parser flags an argument as a LaTeX mathmode object it will be fed into another parser that generates LaTeX mathmode to a Sympy object, then a Sympy object to SSML.

Building off of augustt198&#39;s latex2sympy parser on github, we are able to use ANTLR which is a parser generator to create a tree to convert LaTeX commands into Sympy objects. The Sympy to SSML portion of this mathmode parser uses XML and the sympy library to parse each object. Documentation in regards to the XML structure can be shown below. When parenthesis are encountered within each sympy math object, we add start parenthesis and end parentheses within the document to ensure that our users can comprehend a math equation.

### Issues/Refactoring

There are still a large amount of math commands that our XML document does not currently contain. Hopefully we will expand to higher level math for example calculus equations such as derivatives in being read more fluently. The ANTLR parser generator also has a limitation on certain mathmode equations that it recognizes from LaTeX, with a revamped XML structure to incorporate a larger range of Sympy math objects, it needs to also be addressed that there ANTLR may need to be expanded to support other math features it does not currently include.

## Sub-Story 8: As a researcher I want harder math equations converted to English so I can comprehend them when read aloud.

Description: Having statistics and harder maths be read aloud in our tex parser would be a P1 for our client.