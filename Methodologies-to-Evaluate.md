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
        - TextRank 
      - Abstraction Based Techniques

