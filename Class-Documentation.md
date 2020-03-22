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
<summary> <strong>  User </strong> </summary>

##### Variables:

* String username
* String password
* String email
* String firstName
* String lastName
* Location address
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
* ShoppingCart myShoppingCart


##### Methods:

* void like(Comment comment)
* void dislike(Comment comment )
* void writeComment(String commentText)
* ProductList createList(Product[] products)
* void changePrivacy(ProductList myList)
* void editName(ProductList myList, String newName)
* void addProduct(ProductList myList, Product newProduct)
* void deleteProduct(ProductList myList, Product product)
* void cancelOrder(Order order)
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

* String name
* Enum type
* String productPicture
* Long Price
* Vendor vendor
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

##### Methods:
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
<summary> <strong> Registration </strong> </summary>

##### Variables:

##### Methods:
</details>
</ul>

<ul>
<details>
<summary> <strong> Login </strong> </summary>

##### Variables:

##### Methods:
</details>
</ul>

<ul>
<details>
<summary> <strong> Search </strong> </summary>

##### Variables:

##### Methods:
</details>
</ul>

<ul>
<details>
<summary> <strong> Filter </strong> </summary>

##### Variables:

##### Methods:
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



