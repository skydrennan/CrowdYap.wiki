Welcome to the CrowdYap wiki!
#Description#
The purpose of this site is to provide an online, social buying experience. You connect with your friends and are able to see what they like and follow. As more people follow an item, the cost of the item can be discounted based on number of followers. 
##Functionality#
We have not implemented as much functionality as we would like on this. It is a very basic site that, as of now, does very little. You are able to create a product and view a sample product. We are working on making it so that you can also view all the created products, but we are running into some snags so not sure when that will be available. It also has the functionality to login/register new users. We do this using MongoDB.
##Screenshots#
![Home Screen](https://github.com/skydrennan/CrowdYap/blob/master/home.png)
This is the home screen. You only are allowed to login or register from this screen. Once logged in, more links show up above and you are able to have more functionality.
![Login Screen](https://github.com/skydrennan/CrowdYap/blob/master/login.png)
Simple login screen. Just a username and password gets you into the system. Passwords are hashed and a token is stored so that you are remembered for a while
![Register Screen](https://github.com/skydrennan/CrowdYap/blob/master/register.png)
Register with just a name, username, and password. In the future we definitely will want to add more fields such as name, address (street, city, state, zip...), phone number, email, and even options to store payment information
![Create Product Screen](https://github.com/skydrennan/CrowdYap/blob/master/createProduct.png)
From this screen you can create your new product. It has a drag and drop image adder, as well as a title, description, category, low and high costs, number of followers needed to unlock the low cost, and days to post it. Then you can click post and it will be added to the DB.
We also have a product screen that we need to add a screenshot in for still.