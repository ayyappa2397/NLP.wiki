# Exercise 1

## 1)Why we use stopwords? Why stopwords are not necessary for NLP frequency distribution.

Stopwords are a group of frequently used words irrespective of the language. Stopwords are frequently used in Natural Language Processing (NLP) to exclude words that are widely used which don’t contain useful information

Stop words are not necessary for NLP frequency distribution because they would affect the actual result.


## 2)Based on high frequency words what information you can extract from the graph?

Frequency is the value that specifies how many times a word has appeared in the data. Depending on the frequency of words it is easier to figure out what the information is about.

Based on high frequency words the main context of the information can be extracted from the graph and it determines what the document is about.

 
## 3)Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?

Yes, we can provide different visualizations for frequency distribution such as bar graphs, histograms, etc.

![](https://github.com/ayyappa2397/NLP/blob/main/ICE-1/Another%20visualization.png)

## Code for exercise 1

`import urllib.request`

`from bs4 import BeautifulSoup`

`import nltk`

`from nltk.corpus import stopwords`

`import matplotlib.pyplot as plt`

`response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')`

`html = response.read() `

`soup = BeautifulSoup(html,"html5lib")`

`text = soup.get_text(strip=True)`

`tokens = [t for t in text.split()]  # splitting the words into the list`


`freq1 = nltk.FreqDist(tokens)`

`mylst1 = []`

`for key,val in freq1.items():`
    `if(val < 5 or (key.isdigit())):  # Removing the keys with values less than 5 and Removing the keys which are numerical`
        `mylst1.append(key)`
        
`for i in mylst1:`
    `if(i in freq1):`
        `del freq1[i]`

`plt.title("Frequency Distribution with stopwords")`
`freq1.plot(10, cumulative = False)  #plotting frequency distribution with stopwords`

`clean_tokens = tokens[:]`

`sr = stopwords.words('english')`

`for token in tokens:`
    `if token in sr:`
        `clean_tokens.remove(token)  #removing stopwords`
        
`freq2 = nltk.FreqDist(clean_tokens)`

`mylst2 = []`

`for key,val in freq2.items():`
    `if(val < 5 or (key.isdigit())):  # Removing the keys with values less than 5 and Removing the keys which are numerical`
        `mylst2.append(key)`
        
`for i in mylst2:`
    `if(i in freq2):`
        `del freq2[i]`

`plt.title("Frequency Distribution without stopwords")        `
`freq2.plot(10, cumulative = False)   #plotting frequency distribution with stopwords`


## with stopwords

![](https://github.com/ayyappa2397/NLP/blob/main/ICE-1/with%20Stopwords.png)

## without stopwords

![](https://github.com/ayyappa2397/NLP/blob/main/ICE-1/without%20Stopwords.png)
