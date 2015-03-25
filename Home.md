### Database design
---
**1. URL trie **
---
     trie is created of all the visited url and unique url id is stored in the leaf.
---
**2. Keyword trie**
---
     trie is created of all the keywords present in the webpage and the leaves of this trie holds the binary avl tree of all the url id where the keyword is present along with the frequency of that keyword in the webpage.
---

### Search algorithm
E.g. users searches for "hello world programming"
---
1. it gets the avl tree for each keyword which contains all the url id where that keyword is present
   _Output:_
   3 avl trees
---
2. it gets the intersection of 3 avl trees which will give the url ids that contains all the three keywords
   (most relevant)
---
3. now get the intersection of all possible combinations taking 2 at a time and taking 1 at a time.
---
4. now get the union of all the intersections avl trees.
---
so the final order of the result will be
* the urls containing all the three keywords(arranged in order of frequency of keyword in url)
* the urls containing two keywords (arranged in order of frequency of keyword in url)
* the urls containing at-least one keyword.