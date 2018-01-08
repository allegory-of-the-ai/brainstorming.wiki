While I believe text-based learning is not sufficient for true "understanding" and "reasoning", this is where a lot of advanced work has already been done. Ultimately the goal is to derive the archetypal structures in stories from symbols like musical notation and sound frequencies. The exploration here focuses on doing this archetypal structure extraction using NLP and other text processing methods (per Squad). The resulting "Folkloric Archetypal Patterns" (FAP) model should then be applied to real life situations (again, see Squad - https://rajpurkar.github.io/SQuAD-explorer/)

Once symbolic archetypal extraction has occurred, results can be compared with this initial work and tested using the same methods (like Squad).

Problem - For the initial exploration, I don't want to manually annotate stories. In fact I really don't want to have to manually annotate them at all (that's the problem using musical notation is supposed to solve). Are there already "trained models" I can use that will recognize components of stories?

* NLP in R (see Named Entity Recognition) https://rpubs.com/lmullen/nlp-chapter
* NLP models - http://datacube.wu.ac.at/
* Gensim - https://radimrehurek.com/gensim/index.html
* Skip-thought vectors - https://arxiv.org/abs/1506.06726
  * Github: https://github.com/ryankiros/skip-thoughts
  * Paragraph2vec - https://cs.stanford.edu/~quocle/paragraph_vector.pdf
  * sent2vec using fasttext - https://github.com/epfml/sent2vec/
* The Shapes of Stories (what shapes do wikipedia articles have? how does the shape/s help to build/reinforce context?)
  * Overview of Vonegut's story shapes: http://www.mayaeilam.com/2012/01/01/the-shapes-of-stories-a-kurt-vonnegut-infographic/
  * Vonnegut presenting his idea: https://www.youtube.com/watch?v=oP3c1h8v2ZQ
  * Paper where researchers modeled stories into shapes: https://arxiv.org/abs/1606.07772
* Can we build a contextual model using Mythology and use it as the basis for the Wikipedia articles Q&A? Are there connections that lead to an ability to better answer questions that require additional contextual knowledge? For example is an association made between "Parliament" and "King Arthur's Court" as a governing entity? Does such a connection improve frequency of correct answers that require additional knowledge beyond syntax?
Mythology on Project Gutenberg - 
  * https://www.gutenberg.org/wiki/Mythology_(Bookshelf)
  * https://www.gutenberg.org/wiki/Folklore_(Bookshelf)
  * https://www.gutenberg.org/wiki/Arthurian_Legends_(Bookshelf)
* Computational Folkloristics - https://cacm.acm.org/magazines/2012/7/151230-computational-folkloristics/fulltext
* Using the Emotional Arcs (previously linked paper) for Twitter Sentiment analysis - http://www.uvm.edu/~cdanfort/research/andy-reagan-phd-dissertation.pdf
* Semantic analysis of folklore to identify commonalities (Can we use Named Entity Recognition to identify "dramatis personae"?)  - https://users.cs.fiu.edu/~markaf/doc/j4.finlayson.2016.jaf.129.55.pdf
* Online Archetypal Symbol Archive (ARAS) based on Carl Jung - https://aras.org/search/archive?query=spider
  * Contains a web-searchable archive of images and art works through history and across cultures with detailed descriptions that included symbolic information
  * I've emailed them about API access as there only seems to be a web-searchable interface and HTML layout. To train a model on this we need better structured/annotated text. This could be doable via scraping.
  * Access to the data is behind a subscription paywall. This also concerns me but there are copyright issues around the images so that might be why.
