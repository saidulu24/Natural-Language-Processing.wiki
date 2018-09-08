Natural Language Processing.

Natural language processing (NLP) comprises a set of techniques that can be used to achieve many different objectives. Take a look at the following table to figure out which technique can solve your particular problem.

WHAT YOU NEED                                  ===>>>                   WHERE TO LOOK
======================================================================================================================
Grouping similar words for search                                        Stemming, Splitting Words, Parsing Documents

Finding words with the same meaning for search                           Latent Semantic Analysis

Generating realistic names                                               Splitting Words

Understanding how much time does it take to read a text                  Reading Time

Understanding how difficult to read is a text                            Readability of a Text

Identifying the language of a text                                       Identifying a Language

Generating a summary of a text                                            SumBasic (word-based), Graph-Based Methods: TextRank (relationship-based), Latent Semantic Analysis (semantic-based)

Finding similar documents                                                 Latent Semantic Analysis

Identifying entities (i.e. cities, people) in a text                      Parsing Documents

Understanding the attitude expressed in a text                            Parsing Documents

Translating a text                                                        Parsing Documents

We are going to talk about parsing in the general sense of analyzing a document and extracting its meaning. So, we are going to talk about the actual parsing of natural languages, but we will spend most of the time on other techniques. When it comes to understanding programming languages, parsing is the way to go. However, you can pick specific alternatives for natural languages. In other words, we are mostly going to talk about what you would use instead of parsing to accomplish your goals.

For instance, if you wanted to find all for statements in a programming language file, you would parse it and then count the number of fors. Instead, you are probably going to use something like stemming to find all mentions of cats in a natural language document.

This is necessary because the theory behind the parsing of natural languages might be the same one that is behind the parsing of programming languages; however, the practice is very dissimilar. In fact, you are not going to build a parser for a natural language — that is, unless you work in artificial intelligence or as a researcher, and even in those cases, you are rarely going to use one. Rather, you are going to find an algorithm that works as a simplified model of the document and that can only solve your specific problem.

In short, you are going to find tricks to avoid to actually having to parse a natural language. That is why this area of computer science is usually called natural language processing rather than natural language parsing.