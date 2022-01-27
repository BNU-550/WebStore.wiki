# Background
Our website specialises in selling Phones to students. Our original idea was to sell various pieces of technology but after our design evaluation we concluded that it was better to simplify our project and focus on the main functions.

Upon reach the homepage customers are greeted with a noticeboard detailing competitions, sponsors and news. From here the user can easily browse the brands we have available.

Our website offers numerous phone brands to which the user can access via the navigation bar throughout the website. These phones are locked to specific phone providers as they are supplied by third-party.

The customer can view details of each phone and add any individual phone to their Shopping basket and checkout, from here the user can enter their shipping information and proceed to creating an order.

A user can register an Account
The Administrator can access the staff portal, which allows them to create, edit or delete existing phones.
Customers do not have access to this page


Thank you



### List of Requirements
**Functional Requirements**
* User can search items and read product descriptions
* Remove items from the Shopping cart or add items to the shopping cart.
* User and Manager have separate log in permissions
* Users Log in information is saved to the database upon registering an account
* Each brand has a separate page which displays respective phones
* Can browse various phone brands from the homepage
* From the homepage you can view current promotions on the website, such as upcoming phones
* when browsing phones under each brand you can view phone details
- On each respective phone details page, you can choose to add a phone to cart
* You can add several phones to your cart
* Your cart calculates the total cost of your basket
* Once the user is satisfied, they can checkout through your Shopping Cart this brings them to 
a page where they can enter their shipping information 

* From here you can choose to enter a promocode which will apply a discount

* After successfully checking out you are given a page thanking you for your purchase 
and allows you to return to the homepage



**Non-Functional Requirements**
* The website should have good response time.
* Have an adaptive display depending on users device. 


# Use Case Diagrams
![Use Case Diagrams](https://github.com/BNU-550/asp-team-project-jat/blob/main/JAT/Diagrams/Use%20Cases.png)


# ERD Diagrams
![Entity Relationship Diagrams](https://github.com/BNU-550/asp-team-project-jat/blob/main/JAT/Diagrams/ERD%20Diagrams.png)


# Current Features
This project will be created following the four basic database operations: CREATE, READ, UPDATE, DELETE. These operations are commonly known as CRUD.

**Main Features:**
1. Sellers(Brand deal Sponsors) will have access to **Stock Control**.
2. Stock Control used by Staff/Brand deal Sponsors is a singular interface where the user can **CREATE, UPDATE and DELETE** Products on the database. Stock Control access is limited to the Staff and the brand deal sponsors.
3. Customers have access to the homepage, listing and shopping cart.
4. Listing uses the operation **READ**. This page retrieves data from the database and displays it to the costumer.
5. Listing has a button to add the pretended amount of products to the shopping cart.
6. The Shopping Cart has the option to remove products from an order or increase the amount of the product added to the cart.
7. 
  
**Potential Features:**
1. Login system with different levels of permission.
2. Dynamic homepage.


### Summary

Currently our features are limited but additional features will be included during the maintenance of the website. The maintenance will include bug fixes, performance fixes and other necessary fixes.  As mentioned in the Background our website will have multiple services targeted to university students to make shopping for students much easier and much cheaper for the student. 


