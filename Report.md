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
![Use Case Diagrams](https://github.com/BNU-550/WebStore/blob/master/wwwroot/Images/UseCaseWebStore.PNG)


# ERD Diagrams
![Entity Relationship Diagrams](https://github.com/BNU-550/WebStore/blob/master/images/Screenshot%202022-01-27%20at%2023.40.28.png)

# Project Testing 
The User and Manager have separate permissions. This is to distinguish between which user is given access to a staff portal where a user can add/edit/delete products on the web page.  
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture1.png)  



Users Log in information is saved to the database upon registering an account  
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture2.png)

  

Admins can access the admin portal
   
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture3.png)  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture4.png)
  

The list of Brands is stored in the database. Storing brands in the database enabled us easily categorise phones.
   
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture5.png)
  


The list of Phones is stored in the database. Here we detailed each phone with an Brand, Supplier, Title, price and image
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture6.png)





List of Suppliers are stored in the database  
  
 ![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture7.png)

Each brand displays a page which displays respective phones. 
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture8.png)
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture9.png)




Each respective brand has its own respective page.
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture10.png)



The user can browse various phone brands from the homepage
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture11.png)

  
From the homepage you can view current promotions on the website, such as upcoming phones
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture12.png)


when browsing phones under each brand, you can view phone details
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture13.png)
  
  
On each respective phone details page, you can choose to add a phone to cart
   
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture14.png)
  
You can add several phones to your cart
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture15.png)

Your cart calculates the total cost of your basket
   
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture16.png)









Once happy, you can check out through your Shopping Cart this brings you to 
a page where you can enter your shipping information 
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture17.png)

From here you can choose to enter a promocode which will apply a discount


![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture18.png)
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture19.png)
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture20.png)
 

 

After successfully checking out you are given a page thanking you for your purchase 
and allows you to return to the homepage
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture21.png)


Shopping cart migrates upon signing (having said you had added items to your shopping cart before creating an account)
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture22.png)

  
  
User is directed to Homepage at initial start-up.
  
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture23.png)
 
The user can view each of the product brand pages 
   
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture24.png)

  
The user can view each Phones details
   
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture25.png)
  

From here the user should be able to view the supplier and title of the phone but due to unforeseen errors this is not displayed. 
   
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture26.png)




The user should then be able to add a product to their shopping cart.
 
![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture36.png)
 


  


Using MVC, we encountered a null exception issue which issue caused errors when attempting to display product names.
We developed a prototype which displays how the shopping cart should have functioned.  
  
 ![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture38.png)

The User can then checkout and enter their shipping information.
  
 ![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture39.png)
 



Upon completing their order request the customer is given a ‘Thank you for your order’ message
  
 ![Project Testing](https://github.com/BNU-550/WebStore/blob/master/images/Picture339.png)

COULD NOT ADD MY ACCOUNT BECAUSE VIDEO WAS RAZOR AND WE DID MVC.


# Technology Evaluation


A Razor Page is very similar to ASP.NET MVC. The main distinction between Razor pages and MVC is that the model and controller code is included within the Razor Page itself.   
The key advantage of MVC is separation of concern. Separation of concern means we divide the application Model, Control and View. This allowed us to divide the workload amongst our Team with ease.  
When creating methods in an MVC controller you can create views directly from such methods. This was very beneficial as we could scaffold views as well through this method.
  
![Technology Evaluation](https://github.com/BNU-550/WebStore/blob/master/images/11.png)
   
![Technology Evaluation](https://github.com/BNU-550/WebStore/blob/master/images/22.png)
  
![Technology Evaluation](https://github.com/BNU-550/WebStore/blob/master/images/33.png)

 
 

We were displayed a page where we could scaffold crud views, lists etc.  We found this feature very helpful.
  
Using MVC allowed our team to separate controllers for each view, this also helped us divide workload amongst ourselves and overall kept us on track when developing our project.
  
![Technology Evaluation](https://github.com/BNU-550/WebStore/blob/master/images/44.png)

   

Views we also created through each controller 
  
![Technology Evaluation](https://github.com/BNU-550/WebStore/blob/master/images/55.png)

 

In Razor Pages, the files have more structure. You have a Razor View and the complete code behind a file. Although we opted for MVC during this project we hope to use razor pages in the future.

Overall, we were happy with the decision we made to use MVC. As it a provided us an organised working experience, where each member had a clearly defined section to develop.





# Application Evaluation

As a team we decided to build a web application that would benefit students. Our Aim was to build a web application that students can use as a tool in their everyday lives to make their student life easier and more efficient. This involved creating a Web application which allowed users to purchase various items. An example of a similar website would be Amazon.

Although we are very passionate about this idea, we quickly realised that this was too ambitious to complete by the required deadline, so we decided to simply and specialise our Project to further suit the Assignment brief.
Our team settled on a website which specialises in sourcing the best price for top sought-after Phones used by students. This allowed us to focus on the main functions of the website.

These functions were logging in, displaying different pages which contained phones unique to each respective brand, allowing the user to view the details of each phone, add available phones to cart, view cart summary, enter their information and checkout.

Upon reviewing our previous design, we concluded that building a web application which had numerous sections to which the user could access was too complex at our current stage. Although it was disappointing, we were satisfied with the experience we gained from this project and hope to put these newfound skills to use in future projects.

Overall, we were happy with the changes we made to our project after re-evaluating our design.  We understood our limitations at our current stage, but we were able to construct a prototype within the given space of time. From this we gained the confidence needed to apply these skills into pursuing our original project idea in the future.

If we were given the opportunity to start our application from the beginning with no time constraints, we would have liked to implement more features that would benefit the user. These features would have included a Wishlist which would have allowed users to add various phones to an account specific wish list. From here the user would be able to remove selected items and generate a sharable link that would allow guests to view her Wishlist.
On each Phone details page, I would have liked to have added sub-links which allowed the user to view accessories (such as cases, head/earphones, chargers etc.) associated which each phone. 

To further expand on our web application, we would have liked to have implement a Bundles section. In this section, a user can purchase phones as part of a customisable bundle. The user can select a base phone which includes options of cases and various accessories for the user to select from. Bundles will be set at an exclusive price specifically available to students. A concept we had for our web application was to seek partnership with student discount providers such as UNIDAYS, in hopes of providing the best possible prices for students.

We aspired to create a service that students could benefit from. Upon university verification (via UNIDAYS) the user would be given access to a Buy/Sell page which would allow the student to browse items listed by fellow students. Students can list old tech they may not use to new students who have just enrolled who may not have the funds to purchases such items. This feature stops old belongings from going to waste in hopes of helping new students whilst also help students recycle their items.

Reflecting on our Homepage; as team we understood that we could have preformed better here. If we were to start again, we would have like to display more information about our aims and products we aim to sell. Moreover, we felt the homepage should have been more user-friendly.

Inconclusion, we were satisfied with the result, but we have realised we could have performed better. Minor areas we could have improved would have been the ability for the user to search for products. This feature would boost the overall usability of our web application.
Another usability feature we would have liked to implement would be the ability for the user to sort items by price (High to low, vice versa), featured, top selling etc. 

We had also planned on implementing a membership card feature that would provide a loyal user of our future student discounts on new brand deals and more. The membership would offer a reward system for the user. By using our services, it will give users reward points or discounts. 


# Team Evaluation
Our teamwork on this project was good but still needs improvement in multiple areas. Our job rolls were Amir as project manager, Timmy as lead programmer and Jose as lead designer. we all completed our given tasks to the best of our current abilities. Jose oversaw the design of project in addition to the use case diagrams. He managed to complete them in time for the rest of the team to go through and make last minute changes if necessary. Timothy was the lead programmer and was in charge of the coding side of our project. He managed to lead a team to create a great prototype to present. In addition to working on other parts of the project. Amir was the project manager and oversaw the group project and split the work between the team members. In addition to partially working on other parts of the project. 
  
We all preformed great on our given tasks.  Individually we work great, but this project was to show our group work and we did good in terms of getting the assignment completed in due time. We do need to improve on different aspects of each our job rolls and teamwork skills. The most important skill we all need to improve on is communicating with other team members and our time management skills. Our vital issue was time management because we all had busy schedules due to not having a good work and assignment schedule. During our project we had a couple issues that held us back, but we managed to overcome the issue by researching online on how to fix the problem we had and overcome. 
  
Our biggest problem was migrating part because we initially tried to stat our project on mac because most of our team members had Mac Books and felt that would be the better option. Our issue was that during the migration step the commands or steps weren’t updated to adapt to the latest version of the extension and it wouldn’t successfully complete the migration stage for us to be able to continue. Luckily our lead programmer managed to figure out a solution by researching the problem and solve the migration step to help us complete the group project. I believe that our problem was an issue of not having enough experience on using mac for our main coding software.


