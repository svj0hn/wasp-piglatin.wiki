## Iteration 1 

We had some knowledge in VCS and Git. However, we were fairly unfamiliar with Github and had some problems with pull requests and understanding how they work. It is sometimes a hassle to wrap your mind around how different branches, and local-global repos, work. 

It was also annoying to get all the software installed. Takes 1 hour to install SDK on LiU managed computers for instance. 

Getting the code, tests and ant script was fairly straightforward through modifying available examples. Some people have experience with java, some don't. 

Written by Martin, with input from the others

## Iteration 2

Having a clear set of issues made it very easy to find "something to do next", and the commenting functionality was useful to clarify the scope of certain features prior to implementation (and to remember what was agreed upon).

We had no real issues resolving the few merge conflicts that appeared.

Test-driven development, which was new to some of us, was tried and seems to help with staying "on target" when implementing. Prior to this course, some of us had never used tests in this sense, so making a couple of our own was interesting.

Sometimes, either due to mistakes or experimentation, bad commits were pushed to the master branch, and how to revert these was not immediately apparent (as it is not a feature in GitHub's web UI).

Overall, we felt that with small commit sizes and close physical proximity of each other that the overhead of these methods was larger than the gains, but we can certainly appreciate their benefits when working on larger projects, where we aren't constantly within earshot of each other.

Written by John, with input from the others

## Iteration 3

Initially we had some different views on the code-conventions to be used, but that settled after some time. 

The working on feature branches, rather than directly towards the master branch has clearly proven good since (as said above) mistakes can be (and has been) made. 

Hence, having another set of eyes evaluating the code before merging via the review process has indeed caught some bugs. Valuable has also been that this review process has also allowed the reviewers to propose algorithm improvements, where the proposed implementation indeed passed all the tests, but the algortithm design was still flawed due to lacking test coverage etc.

So, in summation, it all went well, and we clearly see the benefit of reviewing each others' code for the sake of quality.


Written by Andreas, with input from the others

## Iteration 4

Adding Travis CI support was very simple once we got around to it. While it didn't change the workflow for the one making commits (as we ran tests locally before pushing anyway), it was nice for the other participants to see at a glance that everything seems to work, without having to clone and test it manually every time. It also provided quick feedback when doing merges and conflict resolution directly on GitHub.

Reviewing the other team's product took an unnecessary amount of time due to the fact that they had chosen to use another language (Python), with the different tools that came with it, and had created an application that was dependent on external resources that had to be downloaded and installed (NLTK Corpus). The readme provided didn't really cover all of it, but that may partly be because we ran on a different OS than the other team.

In addition to this, our teams weren't really synced, which caused some confusion, as their test suite didn't pass in the version we had access to. 


Written by John with input from the others