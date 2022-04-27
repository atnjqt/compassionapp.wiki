These are components needed for the app to create a compassion module.

# Ratings
* Present images of people who appear in a user's account
* Ask them to rate the people in terms of 1) closeness and 2) complexity of the relationship (feels many emotions)
* Organize the images into the below categories to use in the compassion module. 
* Allow a function to update these ratings 

# Images
## Self 
Images of the user him/herself
* Default
  * The user’s facebook profile photo
  * Google drive

* Customize
  * Option 1
    * Scrape images that are likely to be the user him/herself.
    * Present these images to the user and ask to select the correct ones.
    * Option 1 is necessary for the self-compassion module that needs multiple self photos from past to present.
  * Option 2
    * Ask the user to upload their own "compassion profile" photo.

## Close people 
### High closeness, lower complexity

* Default
  * People who have been in the same photo as the user the most.
* Customize
  * Option 1
    * Scrape images of people who frequently appear in the user's accounts.
  * Option 2
    * Ask the user to upload photos of close people.

## Acquaintances
### Low complexity, mid-close complexity

* Default
  * People who are in the same photo as the user but not very often. 

## Strangers
* Default
  * Faces from profile images randomly selected from the entire pool of the facebook/instagram users

* Customize
  * Prioritize images of other app users

## Difficult people
### High complexity, high closeness
### Low closeness, low complexity
1. (Later version) Add a function to swipe down if difficult
2. One of the options will read "It's hard to wish this person well"
3. Save this information
4. In later practice (e.g., after 2-3 months of daily use), suggest if they would like to try doing the practice with difficult people. 

# Wish phrases
These are wish phrases that will be presented alongside the images
* Default
  * "May I/you/everyone be ____"
  * We will create the list

* Customize
  * In the "compassion profile" page, users can enter in their own wish phrases
    * "I hope to _____"
    * Users start entering and the app will auto-populate with option phrases
* Later version
  * Users can create a wish phrase toolbox that they like to use during their compassion practice

# Geolocation
Users can opt into provide geolocation info
User locations will be used to center on the map for the expansion trial in the compassion module

