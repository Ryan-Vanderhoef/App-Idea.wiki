# Objective
  An app that allows users to store a list of books that they've read and want to read, a list of movies they've watched and want to watch, and a list of games they've played and like to play.  It also allows user to share book, movie, or game recommendations and suggestions with friends, and, hopefully, browse their friend's lists of books, movies, and games.

# Audience
  It is meant for anybody that reads books, watches movies, and/or plays games and would like to keep track of all the books, movies, and games they've used and would like to use.

# Experience
  Users will download and open the app, then login using either email or Facebook.  They will then be able to add items to their book, movie, and game pages.  These items are separated into items they've used, and items they want to use.  Users will also search for friends using the app and will be able to view their friends' lists to see what they like to read, watch, and play.  They will also be able to share books, movies, and games through twitter, Facebook, email, and text message.
  I'd like the app to have a simple, intuitive interface that has a very basic and uniform design with respect to color, icons, and layout.  Apps with similar experiences are: Notes, Calendar, YouTube, WhatsApp, and Yik Yak.

# Technical

## External Services
     App-Idea will use a Parse database to store all the app's users, the users' read books, the users' to read books, the users' watched movies, the users' to watch movies, the users' played games, the users' to play games, and the users' friendships.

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
     Table - used for main book/movie/game screens,  friend list, and friend's timeline
     Scroll - used for selected item, scrolling through information and notes

## Data Models
     User - Name and password
     Book Post - Title, author, ISBN, star rating, have read/to read, notes, picture, date added
     Movie Post - Title, year, star rating, have watched/to watch, notes, date added
     Game Post - Title, console, star rating, have played/to play, notes, date added
     Follow/friendship - To User from User
     Flag - To post, from User, explanation

# MVP Milestones
## Week 3
     Finish sketch mockups - 1 day
     Setup parse database and swift project- 1 day

## Week 4
     Auto layout timeline, Have Read, and To Read pages - 2 days
     Setup Hamburger icon and menu page - 2 days
     Setup timeline, Have Read, and To Read updates through parse - 2 days

## Week 5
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