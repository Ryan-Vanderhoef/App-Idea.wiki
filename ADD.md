# Objective
  App-Idea is an app that allows users to store a list of books that they have read and a list of books that they would like to read.  It also allows users to see what books are on their friends' lists, to share books with friends, and to compare their lists with their friends' lists.

# Audience
  App-Idea is meant for anybody that reads books and would like to keep track of all the books that they have read and would like to.  It can also be used by book groups to discuss books, and for friend groups that enjoy reading and sharing books.

# Experience 
  Users will download and open app, then login using either email or Facebook.  They will then add their books to their Have Read page and to their To Read page.  They will also likely search for friends on the app to see what their friends are reading or are wanting to read.  They will browse through the Timeline/Home screen once they have friends to see what people are reading, and will likely want to add some books to their own To Read list.  After initial use, the user will come back to the app once they are discovered a new book that they'd like to read and add it to their To Read list, or after they have a finished a book to add it to their Have Read list.  The User will share their favorite books with their friends, through email, messages, Facebook, twitter, etc.  These shares will also bring users who receive the notifications to open the app and start using it again.
  I'd like the app to have a simple, intuitive interface that has a very basic and uniform design with respect to color, icons, and layout.  Apps with similar experiences are: Notes, Calendar, YouTube, WhatsApp, and Yik Yak.

# Technical

  ## External Services
     App-Idea will use a Parse database to store all the app's users, the users' read books, the users' to read books, and the users' friendships.

  ## Screens
     Login - Login to the app using either email or Facebook
     Timeline/Home - List of all books recently added to lists of user/friends
     Have Read - List of all books read by the user, accessed through the menu
       Have Read Book - Specific book details from the Have Read list, accessed by selecting a book in Have Read
       New Have Read - Add a new book to Have Read list, accessed by selecting "+" on Have Read
     To Read - Like Have Read, but for books that are on the user's to read list
       To Read Book - Like Have Read Book, but to read
       New To Read - Like New Have Read, but to read
     Friends - List of all of a user's current friends, accessed through the menu
       Add Friends - Search for friends and add them to your Friend list, accessed by selecting the "add friends" button on the Friends screen
       Friend's Timeline - List of all recent books added to lists from a particular friend, accessed by selecting a friend on the Friends page
     Book Club - Page to select friends to compare to read lists with to find common books you want to read, accessed through menu
       Book Club Results - Shows results from Book Club search, accessed through the Book Club page
     Settings - the user's current settings, accessed through the menu

  ## View/View Controllers
     Table - used for main timeline, have read timeline, to read timeline, friend list, and friend's timeline
     Scroll - used for selected book, scrolling through information and notes

  ## Data Models
     User - Name and password
     Book Post - Title, author, ISBN, star rating, have read/to read, notes, picture, date added
     Follow/friendship - To User from User
     Flag book - To book, from User, explanation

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