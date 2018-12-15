Welcome to the fanatic wiki!

Here is the back-end of the application. We use Spring in order to create this part of the application.

## Beans
###  FavoriteBean
This represents the Bean object of a list of a user's favorite movies

###  RatingCountBean
This represents the Bean object of a movie's average rating

###  ReviewBean
This represents the Bean object on a user's review on a movie

### UserBean
This represents the Bean object of a user

## Controllers
### FavoriteController
Controller that implements the services of a user's favorite movies
### LoginController
Controller that implements the services of a user logging in to the application
### MovieViewController
Controller that implements the services of the movies in the application
### ReviewCtronller
Controller that implements the services of the reviews on a movie
### UserController
Controller that implements the services of a user

## Models
### Approval
### Favorite
Represents a user's favorite movies
### Review
Represents a movie review submitted by a user
### User
Represents a user

## Repository
### ApprovalRepository
### FavoriteRepository
Represents the data of a user's favorite movies
### ReviewRepository
Represents the data of a movie's reviews
### ReviewRepositoryCustom
### UserRepository
Represents the data of the users in the application

## Services
### ReviewService
Functionally to a user's reviews on a movie
### UserService
Functionality to a user

## Util
### App
### Log
### Tool
