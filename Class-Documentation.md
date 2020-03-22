# Classes:

<ul>
<details>
<summary><strong> Card: </strong></summary>

##### Variables:

* Long id 
* Int securityCode
* String owner
* Int expirationMonth
* Int expirationYear
* Enum type

##### Methods:

* Void createCard(Int securityCode, String owner, Int expirationMonth, Int expirationYear)
* Void deleteCard(Long id)


</details>
</ul>

<ul>
<details>
<summary> <strong> Notification </strong> </summary>

##### Variables:

##### Methods:
</details>
</ul>
<ul>
<details>
<summary> <strong> Admin extends User </strong> </summary>

##### Variables:

##### Methods:
</details>
</ul>
<ul>

<details>
<summary> <strong> Vendor extends User </strong> </summary>

##### Variables:

##### Methods:

</details>
</ul>
<ul>
<details>
<summary> <strong> NotificationController </strong> </summary>

##### Variables:

##### Methods:
</details>
</ul>

<ul>
<details>
<summary> <strong>  User </strong> </summary>

##### Variables:

* PersonalInformation personalInfo
* Long userId
* Boolean isVerified
* Boolean signedUpWithGoogle
* Message[] chats

##### Methods:




</details>
</ul>

<ul>
<details>
<summary> <strong> Customer <i>extends User </i> </strong> </summary>

##### Variables:

* ProductList[] lists
* ProductList[] orders
* ShoppingCart shoppingCart


##### Methods:

* Boolean like(Comment comment)
* Boolean dislike(Comment comment )
* Boolean writeComment(String commentText)
* ProductList createList(Product[] products)
* Boolean changePrivacy(ProductList list)
* Boolean editName(ProductList list, String newName)
* Boolean addProduct(ProductList list, Product newProduct)
* Boolean deleteProduct(ProductList list, Product product)
* Boolean cancelOrder(Order order)
* Long totalPayment()
</details>
</ul>

<ul>
<details>
<summary> <strong> ProductList </strong> </summary>

##### Variables:

* Product[] products
* String name
* Boolean isPrivate

##### Methods:

* void addProduct(Product product)
* void deleteProduct(Product product)
* void setName(String name)
* Boolean getPrivacy()
* void setPrivacy(Boolean)
</details>
</ul>

<ul>
<details>
<summary> <strong> Product </strong> </summary>

##### Variables:

* Rating rating
* Comment[] comments
* String description
* Date arrivalDate

##### Methods:

* String getName()
* String getDescription()
* Enum getType()
* Vendor getVendor()
* Date getArrivalDate

</details>
</ul>

<ul>
<details>
<summary> <strong>  Order <i>extends Product </i></strong> </summary>

##### Variables: 

* Enum status
* String orderDate
* String deliverDate
* Long trackingID
* String trackingURL

##### Methods:

</details>
</ul>

<ul>
<details>
<summary> <strong> ShoppingCart </strong> </summary>

##### Variables:
* ProductList includedProducts

##### Methods:
* void addProduct(Product product)
* void deleteProduct(Product product)
* void clearAll()
* void buythiscart()

</details>
</ul>

<ul>
<details>
<summary> <strong> Comment </strong> </summary>

##### Variables:

* Float point
* String comment
* User user
* Long numOfLikes
* Long numOfDislikes

##### Methods:

* Long getNumOfLikes
* Long getNumOfDislikes

</details>
</ul>

<ul>
<details>
<summary> <strong> CommentController </strong> </summary>

##### Variables:

##### Methods:
</details>
</ul>

</details>
</ul>

<ul>
<details>
<summary> <strong> Location </strong> </summary>

##### Variables:

* String city
* String country
* String street
* String additional
* Int postalCode

##### Methods:

* String getLocation

</details>
</ul>

<ul>
<details>
<summary> <strong> UserController </strong> </summary>

##### Variables:

##### Methods:
</details>
</ul>

<ul>
<details>
<summary> <strong> PersonalInformation </strong> </summary>

##### Variables:

* String username
* String password
* String email
* String firstName
* String lastName
* Location address

##### Methods:
</details>
</ul>

<ul>
<details>
<summary> <strong> ProductInformation </strong> </summary>

##### Variables:
* String name
* Enum type
* String productPicture
* Long Price
* Vendor vendor
* String description

##### Methods:

* Boolean setPrice(Double price)
* Boolean setName(String name)
* Boolean setType(Enum type)
* Boolean setPicture (String pictureAddress)
* Boolean setDescription(String description)
* String getName()
* Enum getType()
* String getPicture()
* Long getPrice()
* String getDescription()
* Vendor 

</details>
</ul>

<ul>
<details>
<summary> <strong> SearchEngine </strong> </summary>

##### Variables:
* Vendor[] vendorList;
* Product[] productList;

##### Methods:
* Vendor[] searchVendor(String text);
* Product[] searchProduct(String text);
* [] sortby([] listToBeSorted);
* [] filterby();

</details>
</ul>


<ul>
<details>
<summary> <strong> Date </strong> </summary>

##### Variables:

* Int day
* Int month
* Int year
* Int hour
* Int minutes

##### Methods:

* void adjust(Location address)

</details>
</ul>

<ul>
<details>
<summary> <strong> Stock </strong> </summary>

##### Variables:

* Product product
* Enum status
* Location[] deliverableTo

##### Methods:

* void setStatus()
* void addLocation(Location address)
* void removeLocation(Location address)

</details>
</ul>




