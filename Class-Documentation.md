# Classes:

<ul>
<details>
<summary><strong> Message </strong></summary>

##### Variables:

* Int productId
* String text
* Date date
* RegisteredUser sender
* RegisteredUser receiver

##### Methods:

* RegisteredUser getSender()
* RegisteredUser getReceiver()
* Int getSubject()
* String getText()
* Date getDate()
* void setReceiver(RegisteredUser user)
* void setSender(RegisteredUser user)
* void setDate(Date date)
* void setText(String context)
* void setProductId(Int id)

</details>
</ul>

<ul>
<details>
<summary><strong> MessageController </strong></summary>

##### Variables:

* HashMap<RegisteredUser,List < Message >> chats

##### Methods:

* Message createMessage(Int productId,String context,RegisteredUser receiver)
* Boolean sendMessage(Message message)
* Boolean receiveMessage(Message message)
* Boolean validateOrder(Int productId)
* Boolean validateReceiver(RegisteredUser receiver)
* List<Message> getChat(RegisteredUser user)
* HashMap<RegisteredUser,List < Message >>  getChats()

</details>
</ul>


<ul>
<details>
<summary><strong> Card </strong></summary>

##### Variables:

* Long id 
* Int securityCode
* String owner
* Date expirationDate
* Enum type

##### Methods:

* Boolean validateCardId()
* Boolean verify()

</details>
</ul>

<ul>
<details>
<summary> <strong> Alarm </strong> </summary>

##### Variables:

* int threshold

##### Methods:

</details>
</ul>

<ul>
<details>
<summary> <strong> CommentRateSystem </strong> </summary>

##### Variables:


##### Methods:

* Boolean validateComment(Customer customer,Product product)
* Comment createComment(Int rate ,String comment,Customer sender)
* Boolean addComment(Product product,Comment comment)
* void setRate(Product product,Int rate)
* void incrementNumOfReviews(Product product)
* Boolean validateRate(Customer customer,Vendor vendor,Int rate)
* void setRate(Vendor vendor, Int rate)
* void incrementNumOfReviews(Vendor vendor)
* Boolean addReply(Product product, Comment comment, Reply reply)
* Reply createReply(Vendor vendor, Product product, Comment comment , String text)

</details>
</ul>


<ul>
<details>
<summary> <strong> ProductDeliverySystem </strong> </summary>

##### Variables:

* HashMap<Customer,OrderInformation> deliveries

##### Methods:

* void receiveOrderRequest(Customer customer,OrderInformation orderInformation)
* void deliver(Customer customer)
* void setDeliverDate(OrderInformation orderInformation,Date deliverDate)
* void setTrackingURL(OrderInformation orderInformation,String trackingURL)
* void setTrackingId(OrderInformation orderInformation,StringTrackingId)
* void setStatus(OrderInformation orderInformation,String status)
* void updateCustomer(Customer customer, OrderInformation orderInformation)

</details>
</ul>


<ul>
<details>
<summary> <strong> OrderController </strong> </summary>

##### Variables:

* HashMap<Int,OrderInformation> orders

##### Methods:

* void addOrder(OrderInformation orderInformation)
* OrderInformation getOrderInformation(Int orderId)
* void cancelOrder(Int orderId)
* Boolean validateOrderCancellation(Int orderId)
* void updateOrderInformation(OrderInformation orderInformation)

</details>
</ul>




<ul>
<details>
<summary> <strong> NotificationSystem </strong> </summary>

##### Variables:

List <Notification> 

##### Methods:

</details>
</ul>

<ul>
<details>
<summary> <strong> RecommenderSystem </strong> </summary>

##### Variables:

* Stack<Product> recommended

##### Methods:

* Stack <Product> getRecommended
* Boolean validateList()
* void addRecommendedProduct(Product product)


</details>
</ul>

<ul>
<details>
<summary> <strong> Admin <i>extends RegisteredUser<i> </strong> </summary>

##### Variables:

##### Methods:




</details>
</ul>

<ul>
<details>
<summary> <strong> Admin <i>extends RegisteredUser<i> </strong> </summary>

##### Variables:

##### Methods:




</details>
</ul>

<ul>
<details>
<summary> <strong> Vendor <i>extends RegisteredUser<i> </strong> </summary>

##### Variables:

* ProductController productController
* ProductDeliverySystem productDeliverySystem	
* CompanyInformation company	
* Int rate
* Long numberOfReviews

##### Methods:

* Boolean reply(Comment comment,Reply reply)

</details>
</ul>

<ul>
<details>
<summary> <strong> User </strong> </summary>

##### Variables:

String authenticationToken

##### Methods:

* List<Comment> viewComment(Product product)

</details>
</ul>

<ul>
<details>
<summary> <strong> PaymentController </strong> </summary>

##### Variables:

* HashMap<Product,Int> orders
* Card card
* Location billingAddress
* Location deliveryAddress

##### Methods:

* Boolean setBillingAddress(Location billingAddress)
* Location getBillingAddress()
* Boolean setDeliveryAddress(Location deliveryAddress)
* Location getDeliveryAddress()
* Boolean validateDeliveryAddress(Product product)
* Double getTotalAmount()
* Boolean verifyCard()
* Boolean makePayment(Product product)
* void setOrders(List<product> order)
* List<Product> getOrders()
* OrderInformation createOrder(Int orderId,Date orderDate)
* void saveOrder(OrderInformation orderInformation)
* void notifyVendor(OrderInformation orderInformation)

</details>
</ul>


<ul>
<details>
<summary> <strong> ProductController </strong> </summary>

##### Variables:

HashMap <Int,Product> products

##### Methods:

* void changePrice(int id,int newPrice)
* void deleteProduct(int id)
* Int encryptProduct(String name,Enum type,String,Double Price)
* Product createProduct(String name,Enum type,String productPicture,Double Price,String description)
* void setCargoInformation(Enum status, List<Location> deliverableTo)
* void addProduct(int id, Product product)
* void updateDescriptionOfProduct(int id,string text)
* List<Product> getProducts()

</details>
</ul>


<ul>
<details>
<summary> <strong> Guest <i>extends User<i> </strong> </summary>

##### Variables:

* HashMap< Product,Int> shoppingCart
* PaymentController paymentController

##### Methods:

* Boolean signUp(PersonalInformation)
* Boolean signUpWithGoogle()
* Boolean checkOutShoppingCart()
* Boolean createCard(Int securityCode, String owner, Date expirationDate)


</details>
</ul>

<ul>
<details>
<summary> <strong>  RegisteredUser <i>extends User<i> </strong> </summary>

##### Variables:

* PersonalInformation personalInfo
* Boolean isVerified
* Boolean isSignedUpWithGoogle
* MessageController messageController

##### Methods:

* Boolean signInWithGoogle()
* Boolean signIn(String email,string password)
* Boolean changePassword(String email, string password)




</details>
</ul>

<ul>
<details>
<summary> <strong> Customer <i>extends RegisteredUser </i> </strong> </summary>

##### Variables:

* HashMap<Product,Int> shoppingCart
* List<Card> creditCard
* PaymentController paymentController
* OrderController orderController
* ProductListController productListController


##### Methods:

* Boolean sendComment(Int rate, String comment, Customer sender,Product product)
* like(Comment comment)
* dislike(Comment comment)

</details>
</ul>

<ul>
<details>
<summary> <strong> ProductListController </strong> </summary>

##### Variables:

* HashMap<String, List<Product>> lists

##### Methods:

* void createList(String name,List<Product> list)
* void addProduct(String name,Product product)
* void deleteProduct(String name,Product product)
* void updateName(String oldName, String newName)
* List<Product> getListByName(String name)

</details>
</ul>

<ul>
<details>
<summary> <strong> Product </strong> </summary>

##### Variables:

* ProductInformation productInformation
* Enum status
* List<Location> deliverableTo
* Vendor vendor
* Int rate
* Long numOfReviews
* List < Comment> comments
* Date date


##### Methods:

* ProductInformation getProductInfo()
* Vendor getVendor()
* List<Comment> getComments()
* void addLocation(Location newLocation)
* void setDeliverableTo(List<Location> locations)
* void setVendor(Vendor vendor)
* void setDate(Date date)
* Date getDate()

</details>
</ul>

<ul>
<details>
<summary> <strong> Reply </strong> </summary>

##### Variables:

* String reply
* Vendor writer

##### Methods:


</details>
</ul>

<ul>
<details>
<summary> <strong>  OrderInformation </i></strong> </summary>

##### Variables: 

* String productName
* String status
* Int quantity
* Date orderDate
* Date deliverDate
* String trackingId
* String trackingURL

##### Methods:

* void setDeliverDate(Date date)
* void setTrackingId(String TrackingId)
* void setTrackingURL(String TrackingURL)
* void setOrderDate(Date date)
* Date getOrderDate()
* Date getDeliverDate()
* String getTrackingId()
* String getTrackingURL()
* Double getTotalAmount()
* void setQuantity(Int quantity)
* Int getQuantity()

</details>
</ul>


<ul>
<details>
<summary> <strong> Comment </strong> </summary>

##### Variables:

* Int rate
* String comment
* Customer writer
* Long numOfLikes
* Long numOfDislikes
* Reply reply

##### Methods:

* Long getNumOfLikes()
* Long getNumOfDislikes()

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

* String getLocation()
* String getCity()
* String getCountry()
* String getStreet()
* String getAdditional()
* Int getPostalCode()
* void setCity(String city)
* void setCountry(String country)
* void setStreet(String street)
* void setAdditional(String additional)
* void setPostalCode(Int postalCode)
* Boolean validate()

</details>
</ul>

<ul>
<details>
<summary> <strong> AuthorizationService </strong> </summary>

##### Variables:


##### Methods:

* Boolean isAuthorized(String authorizationToken)  
* void setAuthorized(Boolean isAuthorized)
* String getAuthorization(String authenticationToken)
* Boolean checkGoogleSignUpPermission(String authorizationToken)
* void setGoogleSignUpPermission(String authenticationToken)
* Boolean checkUpdateProductInformationPermission(String authorizationToken)
* void setUpdateProductInformationPermission(String authenticationToken)
* Boolean checkUpdateStockInformationPermission(String authorizationToken)
* void setUpdateStockInformationPermission(String authenticationToken)
* Boolean checkSendMessagePermission(String authorizationToken)
* void setSendMessagePermission(String authenticationToken)


</details>
</ul>

<ul>
<details>
<summary> <strong> AuthenticationController </strong> </summary>

##### Variables:

HashMap <String, Date> authenticationSession

##### Methods:

* void sendTermsOfServices()
* Boolean isAuthenticated(String authenticationToken)  
* void setAuthenticated(Boolean isAuthenticated)
* String getAuthentication(String email)
* Boolean signIn(String email,String password)
* Boolean signInWithGoogle()
* void sendPasswordResetEmail(String email)
* Boolean validatePassword(String password)
* Boolean validateUsername(String username)
* Boolean validateLocation(Location location)
* Boolean verifyEmail(String email)
* void setVerified(Boolean isVerified)
* Boolean updatePassword(String newPassword)
* Boolean signOut(String authenticationToken)
* RegisteredUser signUp(Personal Information personalInformation)
* RegisteredUser signUpWithGoogle()
* Boolean checkGoogleSignIn(String email)

</details>
</ul>

<ul>
<details>
<summary> <strong> CompanyInformation </strong> </summary>

##### Variables:

* String name
* String logo

##### Methods:

* void setName(String name)
* void setLogo(String logo)
* String getName()
* String getLogo()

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
* Double Price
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
* Double getPrice()
* String getDescription()
* Vendor getVendor()

</details>
</ul>

<ul>
<details>
<summary> <strong> SearchEngine </strong> </summary>

##### Variables:


##### Methods:

* List<Vendor> searchVendor(String name);
* List<Product> searchProduct(String name, enum type);
* List<Product> bestSellers(List<Product> list);
* List<Product> highToLow(List<Product> list);
* List<Product> lowToHigh(List<Product> list);
* List<Product> newestArrivals(List<Product> list);
* List<Product> sortByRate(List<Product> list);
* List<Product> sortByReviews(List<Product> list);
* List<Product> filterByRate(List<Product> productList);
* List<Product> filterByVendor(List<Product> productList);
* List<Product> filterByRange(List<Product> productList);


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
* void setDay(Int day)
* Int getDay()
* void setMonth(Int month)
* Int getMonth()
* void setYear(Int year)
* Int getYear()
* void setHour(Int hour)
* Int getHour()
* void setMinutes(Int minutes)
* Int getMinutes()

</details>
</ul>






