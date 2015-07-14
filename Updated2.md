# Objective
  An app that allows users to store and share books, movies, and games that they are interested in.  The app allows users to store lists of books that they've read and want to read, lists of movies they've watched and want to watch, and lists of games they've played and like to play.  It also allows user to share book, movie, or game recommendations and suggestions with friends, and, hopefully, browse their friend's lists of books, movies, and games.

# Audience
  It is meant for anybody that reads books, watches movies, and/or plays games and would like to keep track of all the books, movies, and games they've used and would like to use.  There is not really a gender or age bias.

# Experience
  Users will download and open the app, then login using either email or Facebook.  They will then be able to add items to their book, movie, and game pages by pressing the plus screen on each of the home pages - books, movies, and games.  The user may populate the app with there items all at once, or slowly over time.  Once they have added some items to their account, they will most likely browse through the friends page and find friends that are using the app.  They'll select and add their friends and look though the items that their friends have already added to the app.  After using the app for a while the users will update it with new additions to their libraries of books, movies, and games.
  Users will be able to share book, movie, and game recommendations with friends through social media such as twitter and Facebook, as well as through text message and email.  This will potentially bring new users to the app, and will get current users to reopen the app again.
  I'd like the app to have a simple, intuitive interface that has a very basic and uniform design with respect to color, icons, and layout.  Apps with similar experiences are: Notes, Calendar, YouTube, WhatsApp, and Yik Yak.

# Technical

## External Services
     App-Idea will use a Parse database to store all the app's users, the users' items, and the users' friendships.  Each "item" will contain specific fields, such as Title, ISBN, notes, picture(?), as well as the type of item (have read book, to read book, have watched movie, to watch movie, have played game, or to play game), and extra information such as author for books, year of release for movies, and console for games.

## Screens
     Login - Login to the app using either email or Facebook
     Timeline/Home - List of all books recently added to lists of user/friends
     Books - List of all books read by the user, accessed through the tab bar
       Can view all books (have read and to read), or can switch to only have read or to read books
       Add books by pressing the plus sign, manually input title, author etc for now, but hopefully in the future you could just scan the barcode or input the ISBN and the rest of the info would be automatically added
    Movies/Games - Just like the books screens, but for movies/games
    Friends - List of all of a user's current friends, accessed through the tab bar
       Add Friends - Search for friends and add them to your Friend list, accessed by selecting the plus on the Friends screen
       Friend's Timeline - List of all recent items added to lists from a particular friend, accessed by selecting a friend on the Friends page
     Settings - the user's current settings, accessed through the gear at the top of each page

## View/View Controllers
     Tab Bar - main navigation tool for the app, switch between books, movies, games, and friends
     Table - used for main book/movie/game screens, friend list, and friend's timeline
     New Item - brings up menu of creating new items
     Share - brings up menu of sharing options

## Data Models
     User - Name and password
     Book Post - Title, author, ISBN, star rating, have read/to read, notes, picture, date added
     Movie Post - Title, year, star rating, have watched/to watch, notes, date added
     Game Post - Title, console, star rating, have played/to play, notes, date added
     Follow/friendship - To User from User
     Flag - To post, from User, explanation

# MVP Milestones

## Week 3
     Setup parse database and swift project - 1 day
     Auto layout timeline, Have Read, and To Read pages - 2 days
     Setup Hamburger icon and menu page - 2 days
     Setup timeline, Have Read, and To Read updates through parse - 2 days

## Week 5
     Setup timeline, Have Read, and To Read updates through parse - 2 days
     Auto layout new Have Read Book, New Have Read, To Read Book, and New To Read - 2 days
     Setup Have Read Book, New Have Book, To Read Book, and New To Read updates through parse - 2 days
     Test and edit app so far

## Week 6
     Create Friends pages and parse network connections - 2 days
     Start Book Club auto layout and implementation - 2 days
     Test and edit app so far

## Week 7
     Setup user login and settings pages - 2 days
     Test and edit app so far

## Week 8
     Test and edit app so far
     Finalize app 