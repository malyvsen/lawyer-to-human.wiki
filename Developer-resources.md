# lawyer-to-human developer resources
## Target functionality
1. The user uploads a document to the website or just types in/pastes some text
1. Upon receiving the document, the server passes it through OCR if needed
1. The AI analyzes the text, highlighting important parts and generating a summary
1. The server sends the result to the client
1. The website parses the result and displays it in an interactive form
    * Hovering the cursor over a sentence of the summary shows the part of the document that it was based on
    * A button can be clicked to listen to the document (or, better, the website cooperates with blindness aid browser add-ons)
    * The text can easily be enlarged without obliterating the UI

## Links
* [Hackathon website](https://hackathon.miir.gov.pl/)
* [A very similar project, described](https://towardsdatascience.com/nlp-for-topic-modeling-summarization-of-legal-documents-8c89393b1534)

### Frontend
Things will appear here, hopefully :)

### Datasets
* [Extranet UJ](http://extranet.uj.edu.pl) - provides access to [legalis](https://legalis.pl) database of commented legal texts
    1. Log in with USOSweb account
    1. Search for sip.legalis.pl

### OCR
* [Tesseract - pyimagesearch](https://www.pyimagesearch.com/2017/07/10/using-tesseract-ocr-python/)
* [Paperless documentation](https://paperless.readthedocs.io/en/latest/) - uses tesseract internally

### Document summarization
* [NLTK summarization walkthorugh](https://stackabuse.com/text-summarization-with-nltk-in-python/)
* [Keras text summarization](https://machinelearningmastery.com/encoder-decoder-models-text-summarization-keras/)
* [Gensim Word2Vec tutorial](http://kavita-ganesan.com/gensim-word2vec-tutorial-starter-code/)

### Legal
* [Wikipedia - zastrzeżenia dotyczące pojęć prawnych](https://pl.wikipedia.org/wiki/Wikipedia:Zastrze%C5%BCenia_dotycz%C4%85ce_poj%C4%99%C4%87_prawnych) - would be good to provide a note like this on our website
* [GitHub legal disclaimer](https://help.github.com/articles/licensing-a-repository/#disclaimer)