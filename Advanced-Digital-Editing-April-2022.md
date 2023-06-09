# Advanced Digital Editing: a 3-day short course

## Instructors: Dr Gabriel Bodard and Dr Christopher Ohge

## 26, 27 and 29 April 2022, 15.30–17.00 GMT

Have you taken an introduction to the Text Encoding Initiative (TEI), but are unsure of what to do next? Have you started a digital edition, but want to learn more about customisation, querying, and transforming your TEI into publishing formats? Taught by two scholars with years of practical editing experience, this advanced digital scholarly editing module can help take your digital editing further, showing through a mix of asynchronous materials and hands-on online workshops on how to implement advanced computational methods. After a brief refresher on TEI encoding, students will focus on XPath, XSLT, and publishing tools, the building blocks of querying and transforming TEI data.

Please note: Students in this module must have a basic understanding of TEI-XML (for example, previous TEI and digital editing short courses at SAS, EpiDoc workshops, and other DH workshops).

### Software
 
* Please make sure you have downloaded the oXygen [XML editor](https://www.oxygenxml.com/xml_editor/download_oxygenxml_editor.html). You can sign up for a 30-day free trial at https://www.oxygenxml.com/xml_editor/register.html. 
* If you need to, please create an account on [Github](https://github.com/signup) so that you can use our [Issuetracker forum](https://github.com/SASDigitalHumanitiesTraining/TextEncoding/issues) for questions and discussion between the live sessions.

### Files for practice (download and extract to new folder)

1. [Sample XML files](https://github.com/SASDigitalHumanitiesTraining/TextEncoding/raw/master/sample-xml.zip)
2. [XSLT and XML bundle](https://github.com/SASDigitalHumanitiesTraining/TextEncoding/raw/master/XSLT_Exercises.zip)

### Course format

This short course involves a combination of asynchronous and synchronous (live) sessions all hosted virtually. You must watch the relevant video tutorials and practice the exercises before each live session, at which we will review and answer questions, and discuss any other issues that arise. The zoom sessions will be workshops, not lectures.

## Schedule

### Before the workshop:

If you need to refresh or revise your TEI / EpiDoc XML knowledge you can find tutorials and other training materials at:
* [Introduction to TEI](https://github.com/SASDigitalHumanitiesTraining/TextEncoding/wiki/Intro-to-TEI-Feb-2022#tutorials-and-exercises)
* [EpiDoc training workshop](https://github.com/EpiDoc/Tutorials/wiki/London-Bologna-April-2021#video-tutorials)
* [Learn the TEI](https://tei-c.org/support/learn/)

The following tutorials on TEI schema and ODD customisation are optional, but we include them because customisation is an important aspect of advanced editing, and it is a good way to get you thinking about TEI data models:
* [Customisation overview](https://universityoflondon.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=68aa06eb-6a9d-41c4-8ce6-abe800e07419)
* [Roma JS demo 1](https://universityoflondon.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=03ea4fda-80e7-46a2-a136-abe90111345c)
* [Roma JS demo 2](https://universityoflondon.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=ac1fc1c5-88c0-4c1a-98f4-abe901155920)
* [Roma JS 3](https://universityoflondon.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=dcf186da-9aaf-4f02-a63f-abe9011a6711)
* [Example](https://universityoflondon.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=6dbfd64b-8332-46ed-955b-ad2d00d4b9cb)

### Day 1: Tuesday April 26, 2022

15:30–17:00 (UK time): live zoom session: introductions, discussion, TEI refresher exercise.

To watch and practice before session 2: 
* [What’s the difference between CSS, XPath, XSLT and XQuery?](https://youtu.be/5_Zs2MkvHd4) ([slides](https://docs.google.com/presentation/d/1lqbK5Uw85zqelxh71n_N5vGxJ5JR_1Hyue81R1Jnx88/present)) (Gabriel Bodard and Christopher Ohge) (20 min)
* [Introduction to XPath I: What is XPath and what is good for?](https://youtu.be/4_oLT6fhHUY) ([slides](https://docs.google.com/presentation/d/1h4W_zQnXcRU2xf55d5JnNDeLA2oAB7CMMUvHQu7zxh0/present)) (Christopher Ohge) (15 min)
* [Introduction to XPath II: Concepts and Syntax](https://youtu.be/_xjbwehygrE) ([slides](https://docs.google.com/presentation/d/1KgXAhpcxO_fCz1IiZrWKzrIgcmXrLQBTgmobAGFaV4k/present)) (Christopher Ohge) (20 min)
* [Introduction to XPath III: Axes review and quiz](https://youtu.be/VK34GCcJ0gg) ([slides](https://docs.google.com/presentation/d/1CKcX0yNKbOk1saq3BrJqCuiy_O793eXNMRPxIGwbHbg/present)) (Christopher Ohge) (23 min)

#### Notes from the first session

* For analytic encoding, see [Chapter 17](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/AI.html) of the *TEI Guidelines*.

* Regular expressions: see the [Wikipedia entry](https://en.wikipedia.org/wiki/Regular_expression).

* NLP = Natural Language Processing. Melanie Walsh has a good tutorial if you’re interested in NLP at https://melaniewalsh.github.io/Intro-Cultural-Analytics/05-Text-Analysis/13-POS-Keywords.html?highlight=nlp

### Day 2: Wednesday April 27, 2022

15:30–17:00 (UK time): live zoom session: exercises and questions on XPath

#### Exercises Part I:

**Aims of XPath Exercise**
- Gain familiarity with traversing and searching your XML tree	
- Understand the basic syntax for XPath functions	
- Understand how to generate statistics about your document using XPath

(Use the bad-hamlet.xml file)

1. Path expressions
- Write an absolute path that finds all speech elements
- Write an absolute path that finds all role attribute values in the cast list
- Write a relative path that finds all speaker elements
- Write a relative path that finds all who attributes

2. Axis expressions
- Write an axis expression that finds all sibling elements of second-level divs
- Write an axis expression that finds all parent nodes of stage elements
- Write an axis expression that finds all speeches that come before or after a Hamlet speech.

3. Predicates
- Find all speech elements for all speakers except Hamlet
- Find all speech elements by Hamlet and Ophelia
- Find the last line of each speech by Ophelia

#### Exercises Part II:

4. Functions
- Write a function to count speakers
- Write a function to list only the distinct speakers (so a list of the speakers)
- Write a function to return all lines in speeches that contain the string ‘Hamlet’ (except speaker elements)
- Find the string length of each of Hamlet’s speeches.
- Write a function to return all first lines of speeches greater than 100 characters
- Calculate the average character count of Hamlet’s speeches.
- List the distinct values of each speaker (i.e. list of characters) in Act 1

#### Bonus exercises: XPath Builder

- Use the previous expression to build a list of distinct values of each speaker separated by commas
- Write an XPath expression to generate an alphabetised list of words spoken by Ophelia that came after ‘I’.

#### Exercise answers

Find the answers to the XPath exercises [here](https://github.com/SASDigitalHumanitiesTraining/TextEncoding/blob/master/xpath-exercise-answers.md).

#### To watch and practice before session 3:

* [How to run XSLT on XML in Oxygen](https://youtu.be/SXFpIH1Xt70) (Christopher Ohge and Gabriel Bodard) (15 min)
* [Rendering an edition in HTML: primer](https://youtu.be/o4sgctIi3fE) ([slides](https://docs.google.com/presentation/d/1NEJYXDDnuFagYcJ7nwpYoGQKwQ40XpQ7O08Ac7byzr4/present)) (Gabriel Bodard) (20 min)
* [XSLT 1: Basics: push processing](https://youtu.be/ayhecEivVOI) ([slides](https://docs.google.com/presentation/d/1GmepHKDEKfIkF1BjjvlKTkVuQPRettj_qfC4yFogchQ/present)) (Gabriel Bodard) (35 min)
* [XSLT 2: Advanced features: pull processing](https://youtu.be/AsPNOMrWe8E) ([slides](https://docs.google.com/presentation/d/1HrOiJknPb-OfJd4HOwYJbme0bRW1CLi7ZK4jgRpSLg4/present)) (Gabriel Bodard) (30 min)
* [ZIP package for XSLT exercises](https://github.com/SASDigitalHumanitiesTraining/TextEncoding/raw/master/XSLT_Exercises.zip) (download and extract to new folder)

### Day 3: Friday April 29, 2022

15:30–17:00 (UK time): live zoom session: exercises and questions on XSLT; feedback

#### XSLT exercise 1: “Push!”

* Take the file `Dawn-1-1-1.xml` from `/xml` directory
* Take the stylesheet transformer.xsl from /xslt directory
* Create a new Oxygen transformation scenario to apply the stylesheet to the xml file
   * What do you see? Why?
   * What would you like to see?
   * What templates do you need to add to get there?

#### XSLT exercise 2: “Pull!”
* Take the xml file `bad-hamlet.xml` from the `/xml` directory
* Starting from the transformer.xsl and cruncher.xsl stylesheets, which we used on the Dawn file, create a new stylesheet to look for-each `<castItem>`
* Create a list of all the lines spoken by each cast member
   * Can you find unique lines?
   * Can you sort lines alphabetically?
   * Can you think of anything else useful to do with them?

#### Example solutions for exercises:
* [Exercise 1 (version 1)](https://github.com/cmohge1/lrbs-digital-editing-advanced-2019/raw/gh-pages/transformer-spoiler.xsl)
* [Exercise 1 (version 2)](https://github.com/cmohge1/lrbs-digital-editing-advanced-2019/raw/gh-pages/text-conv.xsl)
* [Exercise 2](https://github.com/cmohge1/lrbs-digital-editing-advanced-2019/raw/gh-pages/exercise2-spoiler.xsl)

## Other resources:

* [David Birnbaum's XPath intro](http://dh.obdurodon.org/introduction-xpath.xhtml)
* [Elisa Beshero-Bondar's 'Up Transformation' DHSI class](https://ebeshero.github.io/UpTransformation/)
* [W3Schools on XPath](https://www.w3schools.com/xml/xpath_intro.asp)
* [W3Schools on CSS](https://www.w3schools.com/css/)
* [W3Schools on XSLT](https://www.w3schools.com/xml/xsl_transformation.asp)
* [EpiDoc Stylesheets](https://github.com/EpiDoc/Stylesheets)