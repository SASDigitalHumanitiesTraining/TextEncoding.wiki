# Introduction to TEI for scholarly texts

## February 21, 23, 25 2022, 15.30 GMT

### Tutors: Gabriel Bodard & Christopher Ohge 

<img alt="TEI for scholarly texts" src="https://symphony-live-new2.s3.amazonaws.com/11sn8KTsgPbJ2kDhhrgaQqPlREWXX1eFlhXlvomQgS4TPBTkPqNh4gmQGcxVuoTS/Introduction%20to%20TEI%20for%20scholarly%20texts.png" width="300" align="right"/>

This workshop introduces the use of TEI (Text Encoding Initiative) for marking up literary and historical texts and critical editions in XML. Delivered via a mix of asynchronous video tutorials and brief live sessions on Monday, Wednesday, and Friday, we will offer basic instruction in encoding scholarly editions in TEI using a standard XML editor. Participants will be introduced to two different approaches to TEI usage and subsets (including EpiDoc for ancient texts, and modern multi-genre manuscripts), and have the opportunity practice the skills learned on their own texts (or some sample texts provided) and ask for help and feedback throughout the workshop as required. No prior experience in XML or coding is expected.

By the end of the workshop, students will have a working familiarity with TEI structures and vocabularies, and be able to articulate what models might be appropriate for specific editions.

### Software

You will need at least a basic text editor to do the exercises. We suggest that you download the oXygen (https://www.oxygenxml.com/xml_editor/download_oxygenxml_editor.html) XML editor, which is an integrated development environment for XML editing and publishing. You will need to request a 30-day free trial at https://www.oxygenxml.com/xml_editor/register.html. 

If you'd rather use a free text editor, [Atom](https://andrewdunning.ca/getting-started-editing-tei-xml-atom) or [Visual Studio Code](https://code.visualstudio.com/) would also suffice.

If you would rather not download software, there is also a web-based text editor
for TEI XML: https://tei-web-editor.herokuapp.com/

### Schedule

**Day 1** (21 Feb): 15:30 UK time (GMT): Welcome; introductions; group discussion of text modelling.

**Day 2** (23 Feb): 15:30 UK time (GMT). Review exercises from Day 1.

**Day 3** (25 Feb): 15:30 UK time (GMT). Review exercises from Day 2 and workshop review.

### Tutorials and exercises

### Day 1 (Monday and Wednesday)

#### Text modelling

We will start Day 1 with a group discussion on text modelling, which is an important thinking process to undertake before encoding. [Here are the slides](https://github.com/SASDigitalHumanitiesTraining/TextEncoding/raw/master/Text%20Modelling_TEI_22.pdf) from a brief intro to modelling.

#### Introduction to TEI (Monday & Wednesday)

The following videos introduce you to the basics of TEI XML encoding, including the eXtensible Markup Language (XML), what the TEI is, and how to use the oXygen XML editor to encode your documents.

- [Rules of XML](https://youtu.be/qS5ZdfwMfIA) ([slides](https://tinyurl.com/xmlrules)) (Gabriel Bodard) [19 min]
- [Introduction to TEI XML](https://youtu.be/Bu5L8xEmHwI) ([slides](https://github.com/SASDigitalHumanitiesTraining/TextEncoding/raw/master/intro-to-tei-xml-2022.pdf)) (Christopher Ohge) [17 min]
- [Introduction to Oxygen](https://youtu.be/TO5ouQPQVIs) (Gabriel Bodard) [23 min]

Now that you have a basic understanding of XML and TEI, and how to encode documents using the oXygen editor, let's examine the TEI 'core' modules (that is, the modules that documents tend to have).

- [TEI CoreModules](https://universityoflondon.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=f1c93be4-9685-4848-8ba7-abe2010b561f) ([slides](https://github.com/SASDigitalHumanitiesTraining/TextEncoding/raw/master/slides/TEI_core_module.pdf)) (Christopher Ohge) [12 min]

The video tutorials below are not strictly required, but they introduce you to a variety of TEI encoding methods for particular purposes, from encoding basic prose structure, poetry, performance texts, critical apparatus, names, and manuscript and object descriptions. 
  
- Walkthrough: [tagging structure of text](https://youtu.be/zkL_JJFBSLU) (Gabriel Bodard) [22 min]
- Walkthrough: [tagging verse](https://www.youtube.com/watch?v=0WahqhB2maE) (Christopher Ohge) [12 min]
  - [Access the poem example](https://www.digitalcollections.manchester.ac.uk/view/MS-ENGLISH-00414-00007/1)
- Walkthrough: [tagging performance texts](https://www.youtube.com/watch?v=HteBv-S2xLU) (Christopher Ohge) [27 minutes]
  - [Access the text of Milton's *Comus*](https://milton.host.dartmouth.edu/reading_room/comus/text.shtml)
  - Access the [example TEI file](https://raw.githubusercontent.com/SASDigitalHumanitiesTraining/TextEncoding/master/comus-performance-text-ex.xml)
- Walkthrough: [Tagging text-critical features](https://youtu.be/aQq-n3wCRbA) (Gabriel Bodard) [25 min]
- [Tagging names](https://universityoflondon.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=891a457a-3801-4d61-b290-abe800ff5d4c) ([slides](https://github.com/SASDigitalHumanitiesTraining/TextEncoding/raw/master/slides/TEI_Names_c.pdf)) (Christopher Ohge) [15 min]
- Walkthrough: [History and description of object](https://youtu.be/4--Ie5qIuGk) ([msDesc slides](https://github.com/SASDigitalHumanitiesTraining/TextEncoding/blob/master/slides/msDesc.pdf)) (Gabriel Bodard and Christopher Ohge) [20 min]

**Exercise 1 (Monday–Wednesday):**

Practice encoding basic features in either a text you are interested in, or choose some from the following list of examples and copy-paste into Oxygen:

* [The first page of the _Iliad_](https://www.perseus.tufts.edu/hopper/text?doc=Perseus%3Atext%3A1999.01.0217%3Abook%3D1%3Acard%3D1) in Samuel Butler's English translation
* [The first page of the _Iliad_](https://www.perseus.tufts.edu/hopper/text?doc=Perseus:text:1999.01.0133) in ancient Greek
* [The start of the _Aeneid_](https://www.perseus.tufts.edu/hopper/text?doc=Perseus%3Atext%3A1999.02.0052%3Abook%3D1) in John Dryden's English translation
* [The start of the _Aeneid_](https://www.perseus.tufts.edu/hopper/text?doc=Perseus%3Atext%3A1999.02.0055%3Abook%3D1) in Latin

Focus first on the two main requirements for a valid TEI document (other than the TEI root):

1. `<teiHeader>`: fill in your basic metadata about publication and source. If you are doing materialist or manuscript study, try to fill in your manuscript description using `<msDesc>`.

2. `<text>`: what needs to be included in your text? What are the essential tags for building structure and tagging semantic features? Will you need front matter, back matter?

### Day 2 (Wednesday–Friday):

#### Approach 1: EpiDoc (Wednesday & Friday)

**Tutorials:**
* [Introduction to EpiDoc Guidelines](https://youtu.be/mK8S-olT34k) (Irene Vagionakis) [13 min]
* [Structure of an EpiDoc Edition](https://youtu.be/sjhB4cxc2wA) ([slides](https://docs.google.com/presentation/d/1CKUF9U3Gc_qWPZiRPLkfGfzlqh7C5u51pzESE6qdfzQ/edit)) (Irene Vagionakis) [18 min]
* [EpiDoc Transcription Quick-Reference](https://youtu.be/TdugL3P_6VI) ([QuickRef](https://sourceforge.net/p/epidoc/code/HEAD/tree/trunk/guidelines/msword/quickref.pdf?format=raw)) (Gabriel Bodard) [10 min]
* [Latin inscription example in Oxygen](https://youtu.be/JuR70GTBouc) (Irene Vagionakis) [17 min]
* [Abbreviations](https://youtu.be/Mi61GlWlbe0) ([slides](https://docs.google.com/presentation/d/1Pg_llzQT1heMs98EgMUT7w1uGY0RgwBgTbpKrVy4cJ8/present)) (Irene Vagionakis) [8 min]
* [Complex lacunae](https://youtu.be/5IldEHfFCeg) ([slides](http://tinyurl.com/gaplacuna)) (Gabriel Bodard) [14 min]
* [Edition metadata](https://youtu.be/mlk1buDWfgU) ([slides](https://docs.google.com/presentation/d/1oC6It_EUlITKul7v9prKn9NMhM5hrd8l__ZQbBwA4eA/present)) (Gabriel Bodard) [16 min]
* [Description of Object](https://youtu.be/wbbRpSKa-ZY) ([slides](https://docs.google.com/presentation/d/1P63Uz6XgYMb1RZd-XIGkmcqiiRt639AxJNTEheqhn14/present)) (Irene Vagionakis) [9 min]
* [Origin and locations of object](https://youtu.be/biQl8iqTtII) ([slides](https://docs.google.com/presentation/d/1yVye7sNb2lhoYbxvLcUlwxbCIPajg_MovR6ugPUCos0/present)) (Irene Vagionakis) [12 min]

**Exercise 2a:**

Try to encode some inscriptions or papyri, either texts that you know already, or copy/paste into Oxygen a few from the following examples:

* [Latin Decree (fragmentary) from Ptolemais](https://ircyr2020.inslib.kcl.ac.uk/en/inscriptions/P.100.html)
* [Latin military epitaph from Cyrene](https://ircyr2020.inslib.kcl.ac.uk/en/inscriptions/C.552.html)
* [Latin building dedication from Lepcis Magna](https://irt2021.inslib.kcl.ac.uk/en/inscriptions/IRT0338.html)
* [Latin verse inscription from Bu Njem](https://irt2021.inslib.kcl.ac.uk/en/inscriptions/IRT0918.html)
* [Greek building inscription from Cherson](https://iospe.kcl.ac.uk/5.14.html)
* [Greek funerary inscription from Tyras](https://iospe.kcl.ac.uk/1.33.html)
* [Greek honorific inscription from Aphrodisias](http://insaph.kcl.ac.uk/iaph2007/iAph120003.html)
* [Greek civic decree from Cyrene](https://ircyr2020.inslib.kcl.ac.uk/en/inscriptions/C.416.html)
* [Fragmentary Latin letter from Roman Egypt](https://papyri.info/ddbdp/c.ep.lat;;2)
* [Greek papyrus from Herakleopolites](https://papyri.info/ddbdp/p.heid;10;447)
* [Greek tax invoice from Hermopolites](https://papyri.info/ddbdp/p.heid;10;457)
* [Proclamation from Oxyrhynchus](https://papyri.info/ddbdp/p.oxy;33;2664)

#### Approach 2: *Bow in the Cloud* Anti-slavery Archive (Wednesday & Friday)

**Tutorials:**

- [Overview of anti-slavery ms collection](https://www.youtube.com/watch?v=LNE6MHNpX0Q) ([slides](https://drive.google.com/file/d/1Z1k13yYYei9ZERAEPjf69GkCqOM-qU4A/view?usp=sharing)) [15 min]

- Walkthrough: [Encoding correspondence](https://www.youtube.com/watch?v=rwuTC6pcN8g) [9 min] 

- [Prose extract transcription with revisions](https://universityoflondon.cloud.panopto.eu/Panopto/Pages/Viewer.aspx?id=6dbfd64b-8332-46ed-955b-ad2d00d4b9cb) [7 min]

**Exercise 2b:**

These exercises have you practicing on three different kinds of texts from the *Bow in the Cloud* archive, but you are free to practice on your own projects if that suits you.

- Correspondence: [Letter from Lord Morpeth to Mary Anne Rawson (1834)](https://www.digitalcollections.manchester.ac.uk/view/MS-ENGLISH-00415-00112/1)

- Poem with revisions: [Elizabeth Walker, 'The Triumph of Freedom' (English MS 415/131)](https://www.digitalcollections.manchester.ac.uk/view/MS-ENGLISH-00415-00131/1)

- Rawson's [Notes to the Preface, with revisions](https://www.digitalcollections.manchester.ac.uk/view/MS-ENGLISH-00415-00199-A-00001/1)