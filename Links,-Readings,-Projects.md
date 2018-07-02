* Interesting, detailed and even makes you ponder a little: [Web Scraping Tutorial with Python: Tips and Tricks](https://hackernoon.com/web-scraping-tutorial-with-python-tips-and-tricks-db070e70e071)


***

  	      
### When did the golden age of The Simpsons end?
[source](http://www.nathancunn.com/2017-10-26-simpsons-decline/)

In Brief:

Author takes ratings of all Simpsons episodes. He assumes there is one watershed moment / jump the shark episode, to mark the end of the golden age. Ratings before and after obey different regimes, distinct Gaussian distributions. He loops through the episodes and as he describes:

> + Pick an episode as the threshold between the golden age and the later seasons
> + Calculate the mean and standard deviation of the ratings for all episodes up to the current threshold episode. Do the same for all subsequent episodes
> + Using these values calculate the likelihood of all the episode ratings—the probability of observing the data you have observed assuming that the data arise from a Gaussian distribution with the means and standard deviations calculated above.
> + Repeat the above steps for a different threshold until you find the grouping which gives the greatest likelihood value.


Other things to keep in mind:

+ A commentator adds a valid point: 
  > Why not just pick the episode that maximizes the difference in means?

+ **Survivorship Bias** ([wikipedia](https://en.wikipedia.org/wiki/Survivorship_bias)]):

  > Survivorship bias or survival bias is the logical error of concentrating on the people or things that made it past some selection process and overlooking those that did not, typically because of their lack of visibility.

  In the context of the article - those that still rate episodes in the 2X seasons, are the more hardcore fans that still watch the show and care enough to leave a rating.


+ Keep in mind IMDB wasn't around / popular in the early seasons, so any ratings for early seasons were probably given in retrospect (excluding reruns). 



***
