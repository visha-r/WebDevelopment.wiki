Week 7 - MongoDB

The experiments are getting more and more challenging and interesting! It was MongoDB week and the complete MEAN stack is here. I spent more time configuring the application with MongoDB cartridge in the remote server. Finally got everything synced up with my local and worked on the following experiments :

1. MongoDB experiment exhibiting CRUD operations 
2. MongoDB documents with one-to-many mapping 
3. MongoDB with RESTful API 
4. Search menu by category and managing shopping cart information 
5. User registration

First I just wanted to make sure that I am comfortable with the basic CRUD operations in MongoDB. So I targeted on a simple experiment that can insert, read, update and delete the product information.

For the 2nd experiment, I used a collection schema whose documents has one-to-many relationship. As the project that I am going to do has to deal with one-to-many relationship, I thought this would help me better. In my application, one product can have more than one reviews thereby exhibiting one-to-many relationship. So this experiment shows how to add reviews to a product thereby updating the product schema.

It wasn’t really interesting with just few data that too hardcoded in the server. Using RESTful API can get me thousands of records to play with. So my 3rd experiment focused on using the database along with RESTful API. Here, the user can save his favorites in the database and see them later. The database instead of storing the entire product information, stores on the unique identifier that is needed to fetch data from the remote server thereby saving space.

In the previous experiments, the user has to specify the product manufacturer and fetch the products. I just wanted to make the users life easier by making the search menu more refined through better classification. Also this experiment lets user to do the actual shopping by adding products to his cart.

As the user was enforced to use the predefined username and password in the previous experiments, this experiment deals with user registration. The user can register giving all his information along with his preferred username and password. Once he is registered, he is all set to proceed with shopping!!

An online shopping application with basic features has been built through this week’s experiments all of which use MongoDB primarily.