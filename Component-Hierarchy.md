GENERAL

* Logged Out
    - Search bar
    - Bannerhead (with sign in and sign up options)
* Logged In
    - Nav Bar
      + Top Level Component that remains static as long as the user remains logged in.
      + Displays username at all times
    - Song Index
      + Has a song index container and song index items
      + Manages song slice of state to get this information.
* Song Player
   - Song Player Container with access to songs and player slice of state
   - Remains static across all pages as long as user is signed in. 
** //I also want to talk about this tomorrow, not sure which approach to take* *
* Route `"/"`

USER SHOW PAGE

- Nav Bar
  + Please see above for details
- User Show
  + No need for container since the logic for filtering songs will be incorporated into the song reducer
  + User Show Header (presentational, no functionality)
- Song Index
  + Same component as above, but reducer will remove all songs from state and only include those that are either liked or uploaded by the user, depending on the option selected. 

**// Want to chat about this part tomorrow, I have a question about two approached I want to take for this. **

- Route `"/users/:userId"`
   + If liked link selected, route changes to `"/users/:userId/liked"`

SONG SHOW PAGE

- Nav Bar
  + Please see above for details
- Song Show
  + Song Show Container which grabs the relevant song based on the url params and filters the relevant comments from state based on the comments id array in each song object of state.
  + Song Show header with similar setup to Song Index Item, but due to stylistic differences, will be separate component.
  + Comments Index displaying all comments available in state and creating a comment index item for each one
- Route `"/songs/:songId"`

SESSION FORM

-Session Form
 + Has a session form container that will change the action and contents of the form depending on whether the user is signing up for signing in. 
- Modal Sign In/Sign Up Display
- On sign in, redirects to general page with feed
- Route `"/users/signup"` or `"/users/signin"`