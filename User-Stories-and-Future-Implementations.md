# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
     * When I'm on the /signup page:
          * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
          * I would like the website to log me in upon successful completion of the sign-up form.
               * So that I can seamlessly access the site's functionality
     * When I enter invalid data on the sign-up form:
          * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
          * So that I can try again without needing to refill forms I entered valid data into.
### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
     * When I'm on the /login page:
          * I would like to be able to enter my email and password on a clearly laid out form.
          * I would like the website to log me in upon successful completion of the lob-up form.
               * So that I can seamlessly access the site's functionality
     * When I enter invalid data on the log-up form:
          * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
               * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
     * When I'm on either the /signup or /login pages:
          * I can click on a Demo User button to log me in and allow me access as a normal user.
               * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
     * While on any page of the site:
          * I can log out of my account and be redirected to a the home page.
               * So that I can easily log out to keep my information secure.

## 1. Personal Recipes
### Upload Recipe
* As a logged in user, I want to be able to post my recently made food product and its recipe
     * When I'm on the /new-recipe page:
          * I can link a recipe from another site
          * I can upload my recently made product through an image following the recipe I submit
               * So that I can keep track of my recipes with a visual representation of it (tracking my personal progress)
          * I can give my food specific tag(s) like breakfast or dinner
               * So I can easily find specific recipes I made in the past by clicking a tag
          * I can choose to make my recipes public or private
               * So that others can see my progress only if I'm comfortable with it
### Viewing Recipes 
* As a logged in user, I want to be able to see all my recipes I've tried and uploaded so far. 
     * When I'm on the my-recipes page:
          * I can view the 5 most recent recipes I tried
          * I can sort my recipes based on tags chosen for them (i.e. soups, deserts, brunch)
               * So that if I'm looking for a certain type of food I've made in the past I can easily navigate to it

* As a logged in or logged out user, I want to be able to see all recipes available on the site
     * If a logged in user has set their uploaded recipe to public, any user should be able to see it
     * There should be basic recipes that all users can see 
          * If a logged out user clicks on "Try this recipe", they should be prompted to a log in/sign up button
### Updating Recipes
* As a logged in user, I want to be able to edit my recipe(s) and add a new image to them.
     * When I'm on /my-recipes/:id page:
          * If I want to update my recipe image, there should be an update button
               * So I can see my improved product following the recipe
               * The old image will be archived
                    * So you can compare your newest product to your earlier iterations
### Deleting Recipes
* As a logged in user, I want to be able to delete my recipes I no longer desire
     * When I'm on my-recipes/:id page:
          * I can click "Delete" to delete a recipe from my-recipes
## 2. Notes 
### Create Notes on Recipes
* As a logged in user, I want to be able to create my own notes on recipes
     * If it's my own recipe, others will be able to see the notes (if the recipe is public)
     * If its not my own recipe, only I will be able to see my notes
### Viewing Notes
* As a logged in user, I should be able to see all notes written by me, along with notes others have wrote on their personal recipes (if public)
     * I can see them right under the recipe
          * If I have notes on someone else's recipe, they will be under the original author's (on the site) notes if there are any
* As a logged out user, I can only see other notes.
### Editing Notes
* As a logged in user, I should be able to edit my notes 
     * A button, edit, should be under the notes
### Deleting Notes
* As a logged in user, I should be able to delete my notes
     *A button, delete, should be under the notes
## Future Implementations
### Achievements
* As a logged in user, you can achieve small goals through uploading multiple food items with certain tags
     * For example, creating 5 items labeled "Soup" would give you a very cool cosmetic bronze badge in some achievements tab
### Achievements (2)
* As a logged in user, if anyone else uses your recipe you took and posted on this site, your recipe will be awarded with a point or something
     * This would be a more random achievement good boy point system
          * Users should feel slightly more incentivized to socialize through the app if successfully hooked even a little from this feature
## Bonus Features
### 1. Bookmarks
* As a logged in user, you can bookmark other recipes, or even your own 
     * So you can easily get to recipes you want to try in the near future
### 2. Light/Dark mode
* As a logged in or out user, you can change the theme to light or dark
     * If logged in, your settings for light or dark mode should save
     * If logged out, your cookies now have priority for light or dark mode