While I believe text-based learning is not sufficient for true "understanding" and "reasoning", this is where a lot of advanced work has already been done. The exploration here focuses on doing archetypal structure extraction using NLP/NLU and other text processing methods (per Squad). The resulting "Folkloric Archetypal Patterns" (FAP) model should then be applied to real life situations (again, see Squad - https://rajpurkar.github.io/SQuAD-explorer/)

This map of archetypes can then be applied to Squad to see a) if there are any improvements in inductive reasoning questions and b) what connections are made between entities/themes in the stories and the archetypes in the model.

Problem - For the initial exploration, I don't want to manually annotate stories. In fact I really don't want to have to manually annotate them at all. 1) Are there already "trained models" I can use that will recognize components of stories? 2) Can we use Named Entity Recognition?

## NLP/NLU

* Semantic Parsing on Freebase from Question-Answer Pairs - https://cs.stanford.edu/~pliang/papers/freebase-emnlp2013.pdf - " the  noise  and  the  difficulty  in  canonicalization make it hard to perform reliable composition, thereby  nullifying  one  of  the  key  benefits  of  semantic  parsing.   An  interesting  midpoint  involves keeping  the  structured  knowledge  base  but  augmenting the predicates," <-- *Can we augment the predicates (somehow) with a model trained on folklore?*
* NLP in R (see Named Entity Recognition) https://rpubs.com/lmullen/nlp-chapter
* NLP models - http://datacube.wu.ac.at/
* Gensim - https://radimrehurek.com/gensim/index.html
* Skip-thought vectors (these are very limited in terms of "understanding") - https://arxiv.org/abs/1506.06726
  * Github: https://github.com/ryankiros/skip-thoughts
  * Paragraph2vec - https://cs.stanford.edu/~quocle/paragraph_vector.pdf
  * sent2vec using fasttext - https://github.com/epfml/sent2vec/
* 4 approaches to NLU (Percy Liang - SHRDLRN) https://medium.freecodecamp.org/how-natural-language-processing-powers-chatbots-4-common-approaches-a077a4de04d4
* SHRDLRN (modern day SHRDLU) - http://shrdlurn.sidaw.xyz/acl16/

## Story Shapes

* The Shapes of Stories (what shapes do wikipedia articles have? how does the shape/s help to build/reinforce context?)
  * Overview of Vonegut's story shapes: http://www.mayaeilam.com/2012/01/01/the-shapes-of-stories-a-kurt-vonnegut-infographic/
  * Vonnegut presenting his idea: https://www.youtube.com/watch?v=oP3c1h8v2ZQ
  * Paper where researchers modeled stories into shapes: https://arxiv.org/abs/1606.07772
  * https://www.theatlantic.com/technology/archive/2016/07/the-six-main-arcs-in-storytelling-identified-by-a-computer/490733/
* Can we build a contextual model using Mythology and use it as the basis for the Wikipedia articles Q&A? Are there connections that lead to an ability to better answer questions that require additional contextual knowledge? For example is an association made between "Parliament" and "King Arthur's Court" as a governing entity? Does such a connection improve frequency of correct answers that require additional knowledge beyond syntax?
* Tone poems and program music - descriptions by the composer accompany the movements, eg, Smetana "Má vlast", Beethoven's 6th Symphony, Dvořák's 8th symphony, Strauss
  * crowd-source labelling, make it a game, or like captcha (some are known others are not, test accuracy of respondant)
  * teach music, how to listen to symphonies; teach a chatbot how to listen to music so it can teach people?
* Current methods for signal processing w/ Deep Learning include visualizing frequencies & then applying visual methods for transformation
* Is there work to create visual representations of stories & potentially apply Deep Learning visual recognition methods?
  * Topic Modeling Use Case - https://emerj.com/ai-podcast-interviews/artificial-intelligence-for-content-marketing-and-content-creation/

## Folklore

Mythology on Project Gutenberg - 
  * https://www.gutenberg.org/wiki/Mythology_(Bookshelf)
  * https://www.gutenberg.org/wiki/Folklore_(Bookshelf)
  * https:// www.gutenberg.org/wiki/Arthurian_Legends_(Bookshelf)
* Computational Folkloristics - https://cacm.acm.org/magazines/2012/7/151230-computational-folkloristics/fulltext
* Using the Emotional Arcs (previously linked paper) for Twitter Sentiment analysis - http://www.uvm.edu/~cdanfort/research/andy-reagan-phd-dissertation.pdf
* Semantic analysis of folklore to identify commonalities (Can we use Named Entity Recognition to identify "dramatis personae"?)  - https://users.cs.fiu.edu/~markaf/doc/j4.finlayson.2016.jaf.129.55.pdf
* Same author as ^^ talking about the dataset - https://academic.oup.com/dsh/article/32/2/284/2957394
* datset for ^^ https://dspace.mit.edu/handle/1721.1/100054
* Online Archetypal Symbol Archive (ARAS) based on Carl Jung - https://aras.org/search/archive?query=spider
  * Contains a web-searchable archive of images and art works through history and across cultures with detailed descriptions that included symbolic information
  * I've emailed them about API access as there only seems to be a web-searchable interface and HTML layout. To train a model on this we need better structured/annotated text. This could be doable via scraping.
  * Access to the data is behind a subscription paywall. This also concerns me but there are copyright issues around the images so that might be why.
