## Glossary
* **User:** a person who is using this application or web service
* **Product:** a thing that can be bought and sold
* **Customer:** a registered user who wants to buy some products
* **Vendor:** a registered user who wants to sell some products
* **Guest:** an unregistered user who wants to look for some products
* **Admin:** a ground user that is controlling the system

## Functional requirements

### 1. User requirements

* **1.1 Signup**
    * **1.1.1** Customer and Vendor users shall be able to signup to the system by providing their:
      * Username
      * Password
      * E-mail
    * **1.1.2** Customer, Vendor and Admin users shall be able to signup to the system via their google account
    * **1.1.3** Vendor users shall be able to provide their location through Google Maps during the signup process
    * **1.1.4** Customer and Vendor users shall be able to verify their account via a link sent by the system to their e-mails

* **1.2 Login**
  * **1.2.1** Customer, Vendor and Admin users shall be able to login to the system by their google account or entering their:
      * Username
      * Password

* **1.3 Search**
    * **1.3.1 Filter**
        * **1.3.1.1** Guest and Customer users shall be able to filter the products according to:       
            *  Average customer review of the product
            *  Vendor of the product
            *  Brand of the product
            *  Price range of the product
    * **1.3.2 Sort**
        * **1.3.1.1** Guest and Customer users shall be able to sort the products according to:       
            *  Best sellers
            *  Newest arrivals
            *  Price
            *  Avg customer review
            *  Number of comments
            *  Rating
    * **1.3.3** Guest and Customer users shall be able to see all the information about the products and vendors
    * **1.3.4** Guest and Customer users shall be able to semantically search a product or a vendor    
    
    
* **1.4 Product Details**
    * **1.4.1** Guest and Customer users shall be able to see a product's or a vendor's information even if they did not search for the product
* **1.5 Comment**
    * **1.5.1** Customer users shall be able to comment on a product or a vendor
    * **1.5.2** Guest and Customer users shall be able to see the comments about a product or a vendor
* **1.6 List**
    * **1.6.1** Customer users shall be able to create a list of products they would like to keep an eye on
    * **1.6.2** Customer users shall be able to name their lists
    * **1.6.3** Customer users shall be able to edit their lists
    * **1.6.4** Customer users shall be able to delete their lists

* **1.7 Shopping Cart**
    * **1.7.1** Customer users shall be able to add products to their carts to order the whole cart
    * **1.7.2** Customer users shall be able to edit their shopping carts
* **1.8 Order**
    * **1.8.1** Customers shall be able to see their active (not delivered) orders
    * **1.8.2** Customers shall be able to see their delivered orders
    * **1.8.3** Customers shall be able to cancel their active orders
    * **1.8.4** Customers shall be able to return their delivered orders
    * **1.8.5** Customers shall be able to see the total amount they spent on orders
* **1.9 Direct messaging**
    * **1.9.1** Customers shall be able to communicate with the vendors about orders
    * **1.9.2** Vendors shall be able to communicate with the platform admins about a certain product or order
* **1.10 Notifications**
    * **1.10.1** Customers shall be able to choose to get notifications for price changes for a specific product via lists
    * **1.10.2** Customers shall be able to choose to set an alarm for a certain price threshold and choose to be notified about it.

## System requirements

1. Signup
    1. With Google account (customer/vendor)
1. Search
    1. Filter
    1. Sort
    1. Semantic search
        1. Find Semantically similar products and vendors based on context information.
1. Discover/suggest categories
1. Distinguish between product sold by different vendors
1. User types
    1. Guest
    1. Customer
    1. Vendor
    1. Admin
1. List
    1. User lists should be private
1. Shopping cart
1. Order
    1. Show sufficient information about the orders
        1. Order date
        1. Product price
        1. Cargo information
        1. Delivery date
1. Price tracker
    1. The system shall track the prices of the products
1. Notifications
    1. Should notify users of direct messages
    1. Should notify users of price changes
    1. Should notify users of their price alarms
1. Recommendation system
    1. The system should  recommend certain products to the users based on their interactions on the platform.




