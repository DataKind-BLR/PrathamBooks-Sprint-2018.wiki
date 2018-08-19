## Goal
The goal of this project is to evaluate different methodologies (& build prototypes) for automatically generating tags associated with a story. That is going to help StoryWeaver platform in two ways:

1. The internal search engine may utilize theses auto-generated tags and hence the discoverability inside the platform will increase (Right now, there are stories which are not tagged. At the same time, there are stories which have "not so meaningful" tags).

2. These tags can be embedded within web pages (for each story). That will enhance the discoverability of the contents (stories) via the external search engines (e.g. Google, bing etc).

## Realistic Goal
Although StoryWeaver have 110+ languages, initially we are targeting only stories in English.

## Different Methodologies
Here are the different methodologies which can be utilized for building prototypes:

1. **Named Entity Recognition (Entity Chunking/Extraction)** :  In a document, there are terms representing real world objects like people, places, organizations etc (proper names). These are called named entities. A possible approach to identify named entities could be to find out the noun phrases in a document (In our case, story). Tools : spacy, StanfordNERTagger (Identifies only person, organization, location)

2. **Different Text Summarization methodologies** : We are going to club different methodologies under this bigger umbrella. The goal is to identify important/influential words or phrases representing various concepts captured in the document(s).

        - Key Phrase Extraction (Terminology Extraction)
        - Topic Modeling
        - Automated Document Summarization

    - **Key Phrase Extraction** : Ideally this should be what we are trying to achieve. Here we try to extract key important terms/phrases from a document capturing the main topics of it. Generally, this methodology will result in one (Key Word Extraction) or more words (Key Phrase Extraction).
      - Collocations
      - Weighted tag–based phrase extraction  

    - **Topic Modeling** :  Using this methodology we try to extract main topics or concepts from a set of documents (corpus). For this methodology to work it is important to have a diverse set of documents (or a corpus). The more diverse the documents are, the more topics we can find out. In formal language, topic modeling helps us in identifying hidden and latent semantic structures in a corpus.
      - Latent semantic indexing (LSI)
      - Latent Dirichlet Allocation
      - Non-negative Matrix Factorization

    - **Automated Document Summarization** :
      - Extraction Based Techniques
        - Latent Semantic Analysis
        - TextRank - [PyTextRank](https://github.com/DataKind-BLR/PrathamBooks-Sprint-2018/wiki/Methodologies-to-Evaluate), [Gensim](https://github.com/megansquire/masteringDM/blob/master/ch7/gensimSummarize.py)
      - Abstraction Based Techniques
 
#### Reference
- Blog : Natural Language Processing is Fun : [Link](https://medium.com/@ageitgey/natural-language-processing-is-fun-9a0bff37854e)
- Blog : A Practitioner's Guide to Natural Language Processing (Part I) : [Link](https://towardsdatascience.com/a-practitioners-guide-to-natural-language-processing-part-i-processing-understanding-text-9f4abfd13e72)
- Text Analytics with Python (Chapter 4 : Text Summarization) : [github Link](https://github.com/dipanjanS/text-analytics-with-python/tree/master/Old_Edition_v1/notebooks/Ch05_Text_Summarization)
- [Automatic Keyphrase Extraction: A Survey of the State of the Art](http://www.hlt.utdallas.edu/~saidul/acl14.pdf)
- Conundrums in Unsupervised Keyphrase Extraction:
Making Sense of the State-of-the-Art - [Link](https://aclweb.org/anthology/C/C10/C10-2042.pdf)
- Research Paper: [A Concept Analysis Scheme of Simple Stories for Learning Resources through Extraction of Domain-based Multimedia Elements](http://online-journals.org/index.php/i-jim/article/download/6568/4357)
