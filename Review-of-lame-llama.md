Review of https://github.com/larsvens/lame-llama

# Martin

It is a little difficult to execute the code, since all required steps were not described. A change of the README has been proposed. 

The project was written in Python instead of the suggested Java. This is fine, but a little extra work for the ones who do not have Python installed. The project isn't about pig latin, it's about rhyming. 

In the code I focused on the main function rhyme_thyme(). It was hard to follow and a little messy, so I proposed some cleanups and some more efficient code. I also added some comments but I don't know if they are correct. Please have a look. See Andreas' comments for motivations. 

https://github.com/larsvens/lame-llama/pull/10

# John

The existing test for rhyme_thyme was checking to see if the program would output "Thyme\n" as a rhyme word for "abcd", which (hopefully) never is the case. As having no test at all is better than having one which fails by default, I suggest simply removing it. After removing it, all tests run successfully on my machine (using Windows and "pyb_", no less).

I thought about how the rhyming functionality could be properly tested, and I'm not sure how. Given that there would, in theory, exist an infinite number of "words" rhyming with any other word, how would we even test it? One idea is to isolate one or a couple of words in the database that have a very well defined set of words rhyming with them (preferably small sets) and check if the result is within that set. Still, that could fail if the database is updated. In addition to this, many words can be pronounced in different ways, which again leaves us with a non-definitive result.

All in all, I think having access to the phonetic spelling of each word is the only way to really test this - only then can the pronunciation (and thus rhyming) be invariably determined.

https://github.com/larsvens/lame-llama/pull/12

# Andreas 

Hi,

Please find below comments on your code from my side:

General:
 - This is not pig-latin translation as was commanded in the task. It may be ok anyway, but that is up to the examiner....
 - You have extremely limitied functionality. Do you feel the level is enough?
 - Code and testcases does not match and need updating. (see below)


Specific files:
* 'ryme_thyme.py'
    - Commented out code should be removed.
    - Reuse of the same variable name in multiple places should be avoided (e.g. usign 'inp') for two different purposes
    - When you have more than one word returned, you always select the first one. But this could very well be the original word, right? You should ensure that that is not in the list.
    - You convert a table to set to list... twice..... not efficient. must be a better way to do so...
    - No commenting whatsoever - would be easier to understand if you had some comments on tricky parts. Or wrt each function. Preferably both.

* 'test_ryme_thyme.py'
    - The first test 'test_rhyme_thyme(self)' does not match the source code but always checks for the word "Thyme" being returned. You should definitely add lots of more tests on many different words.....
     - There is no test for the 'input_from_user' method.
     - The other tests appear ok. 
      - But again, test coverage in below ok. You should add more tests.... 
