#Uber-Coding-Challenge API Doc!

This RESTful API was built for listing movie filming locations in SF. It is written in PHP using Slim Framework and runs on the Heroku platform. It has one resource: movies. 
* For both GET endpoints, the movies resource contains the following properties: id, name, locations (lat, lng). 
* For the remaining POST, PUT, and DELETE endpoints, the movies resource only contains: id, name (for simplification purposes of this challenge - further enhancements would include extending this for all movie properties).

##API Endpoints:

####[Movies](Movies)
* GET / (Used to display very minimal map interface)
* GET /movies
* GET /movies/:id
* POST /movies
* PUT /movies/:id
* DELETE /movies/:id