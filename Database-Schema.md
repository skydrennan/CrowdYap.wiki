#Database Schema

Our database only held two different types of documents. They were Users and Products.

##Users Schema#
The Schema for Users was very simple, including only name, username, and password. We would eventually add a lot more information but this made it easy for an initial iteration, and it will be easy to add more to it.

##Products Schema#
The Schema for Products was a little more complicated. It included the title, description, category, images, low price, high price, days to list the product for, and number of followers needed to move to the lower price. We also keep track of who the seller is, how many more followers are needed to make it go to the lower price, how many of that product are left, and how many people are following the product.