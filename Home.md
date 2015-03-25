Welcome to the search_engine wiki!
# Database design
**URL Trie** is created which holds all the url crawled with unique number at the leaf node.
                                 Root
                                   |
                            stackoverflow.com/
                                            /\
                                     android  java
                                        |       |
                                        1       2
URLs with unique ID
stackoverflow.com/android            ID-1
stackoverflow.com/java               ID-2

**Keyword Trie** is created which holds all the keywords appearing in the crawled web pages.
But instead of having unique id in the leaf. leaf holds a binary avl tree which contains id of all the pages where that keyword is present and also the frequency of that keyword in that web page.
E.g. "program" is present in url id 1,4,6,7
     "keyword" is present in url id 2,4,7

                                          Root
                                        /         \
          |                            P          K
          |                            R          E
          |                            O          Y
Keywords  {                            G          W
          |                            R          O
          |                            A          R
          |                            M          D
                                       |          |
            |                         6(10)     4(4)
            |                          /\         /\
URL id(freq)|                       4(8) 7(9)   2(1) 7(5)
            |                        /
            |                      1(10)

# Search Algorithm
E.g. if user searches for "program keyword"
1.it finds the intersection of two trees and maximum frequency is kept
                             4(8)            4(8) is kept instead of 4(4)
                               \
                                7(9)         7(9) is kept instead of 7(5)
3.transforms this tree on basis of freq now
                            9(7)
                            /
                           8(4)
3.it finds union of two trees containing all the nodes excluding the nodes present in the intersection tree
                             2(1)
                             /\
                          1(10) 6(10)
4.transforms this tree on basis of freq now
                           10(1)
                             /\
                          1(2) 10(6)
5. display the result first the intersection tree then the union tree
so the result for "program keyword"
                  url id 7
                  url id 4
                  url id 1
                  url id 6
                  url id 2
                  *in this order

                             