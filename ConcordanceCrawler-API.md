# Customizing ConcordanceCrawler 

## Simple usage

How can you customize ConcordanceCrawler? The easiest way is to use `LoggingCrawler` class:

```py
from ConcordanceCrawler.core.logging_crawler import LoggingCrawler

crawler = LoggingCrawler()
```

It gives you an infinite generator of concordances. This class logs process of crawling, catches exceptions and errors occurring during visit of links, logs them and continues with other links.

You can also use `ConcordanceCrawler.core.concordance_crawler.ConcordanceCrawler` class, which only allows crawling without logging and error handling. 

Once you create your ConcordanceCrawler or LoggingCrawler object, you can configure it by your own desires and then crawl concordances as in following snippet. It will crawl 20 concordances with a word `Praha`.

```py
for _,x in zip(range(20), crawler.yield_concordances(['Praha']):
    print(x) 
```

### class LoggingCrawler

#### Public methods

- `yield_concordances(words)` -- returns a generator object yielding concordances

 *  `words`: a nonempty list of strings. They are words whose concordances should be
		crawled. It should be a single word, or a single word and its other forms.
		The first one is considered as a dictionary form, links will be found only
		with this form.

- `setup(**kwargs)` -- setup configurable parts of setup (Logging|Concordance)Crawler

 * `**kwargs`: a key=value pairs, keys are configurable attribute names of ConcordanceCrawler, values are their new values all configurable attributes are specified in Visitor.attributes and self.attributes
		