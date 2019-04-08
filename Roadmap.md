
# Mood classifier for songs based on spotify playlists labelled by users

## This is the roadmap of the project
### Bullet points represent "issues" that we can open and work on

* Create work, planning, tasking, versioning and sharing environment (git/github)

* Decide categories (moods)

* Find playlists
  * collect their ID (manually?)
  * assign category label to playlists (for example in a excel sheet, one column ID, one column label)

* Get training data
  * import labelled playlists in R (get_playlist…)
  * get features for each song

* Decide what variable (features) to use (issue 4)

* Variable 
  * danceability	
  * energy	
  * key	
  * loudness	
  * mode	
  * speechiness	
  * acousticness	
  * instrumentalness	
  * liveness	
  * valence	
  * tempo	
  * duration_ms

* Clean the data 
  * Cleaning can mean:
    * making a dataset with only the data (features) that will be needed
    * check correlation between variables to eventually get rid of correlated ones ([Significance test?](http://www.opentextbooks.org.hk/ditatopic/9498))
    * scaling the data so they can be usable in the algorithms that we will decide to use ([Why scaling data?](https://towardsdatascience.com/scale-standardize-or-normalize-with-scikit-learn-6ccc7d176a02) Medium.com, 7 mins read)

* Tag each song with category


* Apply chosen classifier (naive bayse, neural network, …)
  * Choosing classifier: https://www.dezyre.com/article/top-10-machine-learning-algorithms/202

* Test (validation)
  * Confusion matrix

* Comparing the performance of each algorithm with a confusion matrix

