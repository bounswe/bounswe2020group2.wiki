# 1 - Executive Summary

For milestone 2, we planned our scenario after milestone 1 and implemented our functionalities according to our scenario. We focused on completing major functioanlities for customers and vendors (Purchasing a product, reviews, managing orders and products for vendor, etc). And planned to implement remaining functionalities we specified in requirements at milestone 3. Backend team have completed majority of coding one week earlier than deadline to buy other teams time for integrating to endpoints. Thanks to our effective collaboration and feedbacks at last week, frontend and Android teams have successfully integrated their code with backend endpoints. So, as Getflix team, we have provided all features we planned to have in milestone 2 demo.

### Frontend
Implemented Frontend Functionalities
- manage credits cards
- manage addresses
- full checkout process
- make search products work
- remove trending products and replace it with horizontal list of best sellers in each category
- move search bar in header bar, move category under header bar
- add profile page with tabs for (edit, cards, messages, addresses)
- fix all kinds of bugs (routing, race conditions, product card...)
- add product detail page
- add user reviews
- review a product when delivered
- change signup form to take full addresses
- add email verification
- add loading page when doing init
- better token management and injection into http headers
- add mock proxy server for faster development
- add list functionality (only mock)

Planned Frontend Functionalities
- vendor and admin pages
- ability of vendor to:
  - manage products
  - manage orders
- add messaging functionality
- allow reviews during at_cargo order status
- (maybe) improve filters in search panel
  - show list of vendors
  - allow select more than 1 thing...
- implement notification feature for price changes
- integrate lists with backend
- ability of admin to:
  - confirm product adds of vendors
  - manage products (can remove bad products for example)

### Android
Implemented Android Functionalities
- manage credit cards (add, update, delete)
- manage addresses (add, update, delete)
- list of orders for customer
- full checkout process
- add different dialog types
- add fragment animations
- add subcategory page
- fixed all the bugs related to toolbar and navigation
- add product page with detailed info and reviews
- add loading animation
- add filter options page
- add necessary viewmodels and adapters for customer option
- add four vendor pages with necessary viewmodels and adapters(vendor profile, vendor orders, vendor messages and vendor home)
- list and update products for vendor
- redesigned the profile page with more options on it
- redesigned the home page for a better UX with many realistic adapters on it
- redesigned the minimal product layouts on cart, subcategory and home pages

Planned Android Functionalities
- add admin pages
- add more endpoint connections to vendor pages
- add message functionality
- make all the filter options work
- make search products work
- post review
- add email verification
- add ability of admin to:
 - confirm product adds of vendors
 - manage products
- change signup form to take full addresses
- implement notification feature for price changes

### Backend
Implemented Backend Functionalities
- Vendor Functionalities
  - Vendor login and signup
  - Add update and delete products
  - See orders with details
  - Manage status of orders
- Customer Functionalities
  - Add, update, delete and see credit cards
  - Add, update, delete and see credit addresses
  - Searching and filtering products
  - Reviewing a product and seeing reviews of other users
  - See checkout details (price, delivery price, discount)
  - Purchase a products
  - Get past orders 
  - Cancel an order
- Email verification

Planned Backend Functionalities
- Admin
  - Login functionality for admin
  - Managing products
- Customer 
  - Creating lists for products
  - Adding & deleting products for lists
  - Account management (updating profile and changing password)
- Vendor
  - Account management (updating profile and changing password)
- Messaging system
- Notification system
- Completing Google signup and signin functionalities and integrating with frontend and Android



# 2 - List and status of deliverables

# 3 - Evaluation of the status of deliverables (by Abdullah Yıldız)

* **Web Interface:** The frontend application of our project was flawless in the presentation. We have showcased multiple components without any bugs and problems. Planning and implementation are designed by taking user experience into account as discussed in the lectures and lab hours. The functionalities that are presented were in line with our customer's needs. 
* **Android Interface:** Android application of our project was ready and fully functional in the presentation. Previous technical difficulties with the emulator are solved in this milestone. Components in the Android application were in sync with the Web Interface in terms of design and functionality. 
* **Database and endpoints:** Database and endpoints worked as intended during the presentation. We have created data to be used in the presentation specifically for our scenario. We have also formed a test database in case things go out of control with the original database. For once during the presentation, the backend team manually changed the status of an order from the database such that the frontend can present the 'Orders' page and can post a review of a product to complement our scenario.
* **Requirements:** Requirements were already cleared and updated in Milestone 1 so there was no need for any other change for this milestone. A link to requirements can be found in our 

[Wiki page](https://github.com/bounswe/bounswe2020group2/wiki/Project-Requirements)

* **API documentation:** API documentation is being updated by the backend team regularly as they add new endpoints or change models. This way, Android and Frontend teams could work without constant need for the Backend team. 
* **Project plan:** Our project plan is ready and can be found on our wiki page. The project plan has been a directive in planning our work, distributing tasks, and completing the aforementioned deliverables.
* **User scenarios:** User scenarios that we used in the presentation can be found in the report. The scenarios for Frontend and Android teams are arranged by the team leaders and got approved by all team members. Scenarios are arranged to be in line with each other and to complement the flow of the presentation.

# 4 - A detailed explanation of the challenges you met during the development, deployment, dockerizing, and CI/CD processes. (By Mehdi Saffar)

Most of the CI/CD pipeline was well setup from the previous milestone. The only change was for the backend code.

Since the email verification endpoint was implemented, around 5 more environment variables needed to be added. Since backend does not use .env files running the server started to be cumbersome since all of the environment variables needed to passed through the command line. 

With the help of Bekir Yıldırım, we added two files .env.production and .env.development into the root of backend folder. These files would be .gitignored and passed through Slack. 

I adapted the code of settings.py to look for the required environment variables in the following order:

* Attempt to get the value from environment variable
* Attempt to get the value from .env file
* Attempt to get the value from default
* If the environment variable is required throw an exception otherwise return None

I added scripts that would 

1. Copy .env.production to unencrypted-secrets/ folder
2. Encrypts files to secrets/ folder
3. During CI/CD, copy .env.production back to backend
4. Include the file in the Docker image

This not only made it easier to deploy but also to quickly share environment variables by just storing them in a file.

# 5 - API documentation

# 6 - Project plan

| Name                                                         | Duration Start                                 | Finish                            |
| ------------------------------------------------------------ | ---------------------------------------------- | --------------------------------- |
| **Assigned to Backend Team**                            | 16 days 11/3/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Creating initial architecture of Django App (folder structure, core classes and configuration) | 11 days 11/3/20 8:00 AM                        | 11/17/20 5:00 PM                  |
| Setting up JWT authentication                                | 11 days 11/3/20 8:00 AM                        | 11/17/20 5:00 PM                  |
| Database design                                              | 11 days 11/3/20 8:00 AM                        | 11/17/20 5:00 PM                  |
| Implementation of database model classes in code side.       | 11 days 11/3/20 8:00 AM                        | 11/17/20 5:00 PM                  |
| Implementing register, login and token validation functionalities for customer users | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Implementing shopping cart get and add items functionalities | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Implementing Google login                                    | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Implementing products/homepage and product details functionalities | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Unit test development                                        | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Dockerizing backend and database                             | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| **Assigned to Frontend Team**               | 16 days? 11/3/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Initialize frontend folder, setup React, create a package.jso | 6 days 11/3/20 8:00 AM                         | 11/10/20 5:00 PM                  |
| Create initial layout, global state management, routing etc. | 6 days 1/3/20 8:00 AM                          | 11/10/20 5:00 PM                  |
| Add product card component                                   | 6 days 11/3/20 8:00 AM                         | 11/10/20 5:00 PM                  |
| Add signup form component                                    | 6 days 11/3/20 8:00 AM                         | 11/10/20 5:00 PM                  |
| Add search input component                                   | 6 days? 11/3/20 8:00 AM                        | 11/10/20 5:00 PM                  |
| Create login page & login form                               | 6 days? 1/3/20 8:00 AM                         | 11/10/20 5:00 PM                  |
| Add "Trending Products' grid in home page                    | 6 days? /10/20 8:00 AM                         | 11/17/20 5:00 PM                  |
| Add search product page                                      | 6 days? 1/10/20 8:00 AM                        | 11/17/20 5:00 PM                  |
| Add logged in user info on top bar                           | 6 days? 11/10/20 8:00 AM                       | 11/17/20 5:00 PM                  |
| Add shopping cart page                                       | 6 days? 1/10/20 8:00 AM                        | 11/17/20 5:00 PM                  |
| Add profile page                                             | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Add Axios instance, token management, login logout templates | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Design improvements                                          | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Integrate necessary pages with Backend                       | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Add Product page                                             | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Finalize dockerization and deployment pipeline, get ready for production | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| **Assigned to Android Team**                   | 16 days? 11/3/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Initialize the app                                           | 6 days 11/3/20 8:00 AM                         | 11/10/20 5:00 PM                  |
| Implement the bottom navigation bar & necessary navigations  | 6 days 11/3/20 8:00 AM                         | 11/10/20 5:00 PM                  |
| Implement the splash screen                                  | 6 days 11/3/20 8:00 AM                         | 11/10/20 5:00 PM                  |
| Implement the localization of the app(Turkish & English)     | 6 days 11/3/20 8:00 AM                         | 11/10/20 5:00 PM                  |
| Implement the categories page                                | 6 days? /10/20 8:00 AM                         | 11/17/20 5:00 PM                  |
| Implement the favorites page                                 | 6 days? 1/10/20 8:00 AM                        | 11/17/20 5:00 PM                  |
| Implement the cart page                                      | 6 days? 1/10/20 8:00 AM                        | 11/17/20 5:00 PM                  |
| Implement the profile page                                   | 6 days? 11/10/20 8:00 AM                       | 11/17/20 5:00 PM                  |
| Implement the category page                                  | 6 days? 1/10/20 8:00 AM                        | 11/17/20 5:00 PM                  |
| Implement the sign in form                                   | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Implement the signup form                                    | 6 days? 11/17/20 8:00 AM                       | 11/24/20 5:00 PM                  |
| Implement the login endpoint connection                      | 6 days 11/17/20 8:00 AM                        | 11/24/20 5:00 PM                  |
| Deployment                                   | 2 days 11/23/20 8:00 AM | 11/24/20 5:00 PM |
| **Milestone 1** | 15 days 11/3/20 5:00 PM | 11/24/20 5:00 PM |
| **Backend**                           | 24 days 11/30/20 8:00 AM                   | 12/31/20 5:00 PM              |
| Implementing Search-Sort Mechanism    | 4 days 11/30/20 8:00 AM                    | 12/3/20 5:00 PM               |
| Detailed Product and User Profiles    | 4 days 11/30/20 8:00 AM                    | 12/3/20 5:00 PM               |
| Implementing Comment Mechanism        | 6 days 12/3/20 8:00 AM                     | 12/10/20 5:00 PM              |
| Implementing Shopping Cart            | 5 days 12/10/20 8:00 AM                    | 12/16/20 5:00 PM              |
| Implementing Order Mechanism          | 5 days 12/18/20 8:00 AM                    | 12/24/20 5:00 PM              |
| **Android**                           | 24 days 11/30/20 8:00 AM                   | 12/31/20 5:00 PM              |
| Implementing Search-Sort Mechanism    | 4 days 11/30/20 8:00 AM                    | 12/3/20 5:00 PM               |
| Detailed Product and User Profiles    | 4 days 11/30/20 8:00 AM                    | 12/3/20 5:00 PM               |
| Implementing Comment Mechanism        | 6 days 12/3/20 8:00 AM                     | 12/10/20 5:00 PM              |
| Implementing Shopping Cart            | 5 days 12/10/20 8:00 AM                    | 12/16/20 5:00 PM              |
| Implementing Order Mechanism          | 5 days 12/18/20 8:00 AM                    | 12/24/20 5:00 PM              |
| **Frontend**                          | 24 days 11/30/20 8:00 AM                   | 12/31/20 5:00 PM              |
| Implementing Search-Sort Mechanism    | 4 days 11/30/20 8:00 AM                    | 12/3/20 5:00 PM               |
| Detailed Product and User Profiles    | 4 days 11/30/20 8:00 AM                    | 12/3/20 5:00 PM               |
| Implementing Comment Mechanism        | 6 days 12/3/20 8:00 AM                     | 12/10/20 5:00 PM              |
| Implementing Shopping Cart            | 5 days 12/10/20 8:00 AM                    | 12/16/20 5:00 PM              |
| Implementing Order Mechanism          | 5 days 12/18/20 8:00 AM                    | 12/24/20 5:00 PM              |
| Deployment                            | 1 day 12/30/20 8:00 AM                     | 12/30/20 5:00 PM              |
| **Milestone 2**                       | 0 days 12/30/20 8:00 AM                    | 12/30/20 8:00 AM              |
| **Backend**                           | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM                |
| Implementing Direct Message Mechanism | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Implementing Lists                    | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Implementing Notification-Alarm       | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Implementing Recommendation Mechanism | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Annotation                            | 9 days 1/6/21 8:00 AM                    | 1/15/21 5:00 PM                |
| **Frontend**                          | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM                |
| Implementing Vendor Functionalities | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Implementing Direct Message Mechanism | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Implementing Lists                    | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Implementing Notification-Alarm       | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Implementing Recommendation Mechanism | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Annotation                            | 9 days 1/6/21 8:00 AM                    | 1/15/21 5:00 PM                |
| **Android**                           | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM                |
| Implementing Direct Message Mechanism | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Implementing Lists                    | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Implementing Notification-Alarm       | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Implementing Recommendation Mechanism | 9 days 1/6/21 8:00 AM                     | 1/15/21 5:00 PM               |
| Annotation                            | 9 days 1/6/21 8:00 AM                    | 1/15/21 5:00 PM                |
| Test Deployment           | 1 day 1/18/21 8:00 AM | 1/18/21 5:00 PM |
| Milestone 3 | 0 days 1/19/21 8:00 AM | 1/19/21 8:00 AM |

# 7 - User scenarios you presented during the milestone presentation.

# 8 - the code structure and group process should be documented

In this project we are using the following git branching scheme:

* `master` is our main development branch. All accepted PRs merge to it.

* `deploy` is the deployment branch. Whenever we want to deploy our newest changes in `master` we merge from `master` to `deploy` and two Github Actions, one for deploying frontend and one for backend, get triggered automatically. The database is manually deployed.

* All other branches are feature branches. We have agreed that each feature branch should be named as `{team}-{feature-description}` where `team` can be `F` for frontend,   `B` for backend and `A` for android, and `feature-description` is a short description of the purpose of the branch. Example name: `F-add-login-form`,   `B-fix-CORS` or `A-products-recycler-view`.

  Ideally, each feature branch is to be used by a single developer, and should not be merged-from or merge to other feature branch. It strictly branches from `master` and merges back to it. Sometimes, intervention by another member is required so commits from multiple people on the same branch can happen. 

The code work flow is like this:

* In a subteam meeting we discuss the current state of the project and check what things need to be done. Then we try to distribute the tasks fairly among members.
* Each person either opens an issue or directly opens a branch and starts coding
* Once the person feels that they have done most of the work, they can open a PR and assign reviewers.
* When opening a PR, a template is automatically used and is filled by the person. The template can be found inside the `.github` folder in the repository.
* The reviewers take their time to thoroughly review each line of code and run the branch version on their local machine to test if it works as intended.
* The reviewer makes comments on a few code parts and decides if the PR is accepted or requires more changes.
* The person keeps making commits until most reviewers accept the PR.
* The person Squash and Merges the branch to `master` and deletes their branch since it is no longer needed.

Once enough changes are integrated to `master` , we deploy the new app by merging `master` to `deploy` , and once the app is (hopefully) deployed, everyone in our Slack workspace receives a notification from our `Deploy Guy` bot!

So far, 161 PRs have been opened since the beginning of the project.

_PS: Mostly taken from previous milestone report since the workflow didn't change_

# 9 - Assessment of the customer presentation. What did you learn from your interaction about the status and direction of your project?

# 10 - Evaluation of tools and managing the project.
## Mock Service Worker (by Özdeniz Dolu)

During milestone 2 process, as the frontend team we have decided to use this react library called Mock Service Worker. It is a API mocking service that intercepts the requests we are doing to the backend and answers them with mock data that we have specified beforehand in a JS file. We have activated this library only for development so it is not activated on production in the remote. We have find this library really useful for our progress due to following reasons:

- If related backend endpoints have not yet been implemented but we have finished a page in the frontend, we can still write code "as if" the backend is working and mock the data. This way, we don't need a new PR for integrating backend. When the backend is ready, our code is already working. We can finish it in a single PR.
- Our database and backend generally do not send or contain faulty data. Therefore, to test how our frontend reacts with problematic responses, we can just mock those responses to see how our frontend reacts to it. Therefore, it is helpful for testing purposes.
- Even if the backend is integrated, we do not delete the mock data that we created. This mock data is reusable in many cases other than what it was primarily created for. Having a single JS file that contains many mock data that can be useful is helpful throughout the development progress.

## Github Projects (by Özdeniz Dolu)

As group 2, we have decided to use GitHub Projects to manage our progress/issues/PRs in milestone 2. GitHub projects allows us to create a dashboard with different column labels such as "to do", "in progress", "review in progress", "review approved" and "done". Using these cards, we can track the progress easily. Since it is integrated in the GitHub, it allows us to access everything about our project status in a single page therefore it is convenient. Since it is automated, we also do not have to manually track which PR's and issues are closed as they are automatically put into the "Done" section after they are closed. As a group, we have decided to create 3 GitHub projects called m2-frontend, m2-backend and m2-android in order to separately track each team's progress. As for the frontend team, we have been really satisfied with this tool. We are probably going to use it for milestone 3.

## Android Studio (by Murat Can Bayraktar)

Android Team has used Android studio throughout semester. Android Studio is the official IDE developed by Google and later collaborated with JetBrains. Android Studio has a built-in Version Control System(VCS) and this helps the project to be up-to-date for all team members simultaneously. Android Studio also has a built-in emulator which we can choose which APK and Android phone model to run the code and visualize the app. The emulator also makes recording and sharing small feature implementations easier. The records could be attached to the related issue and the issue owner gets opportunity to serve the actual footage to the whole team. 


# 11 - A summary of coding work done by each team member

|         Team Member         | Contributions                                                |
| :-------------------------: | :----------------------------------------------------------- |
|       A. Furkan Varol       | At the start of Milestone 2, I refactored the Profile Page. Transformed the simple design of this page into a tabs pane. In addition to updating the profile, several functionalities are either relocated into the profile page or implemented for the profile page such as displaying order history, cards, addresses, and messages by teammates. Then I created the Best Sellers component which is used on the Home Page and the Product Page. This is a horizontally scrollable list that displays multiple products. I used the search endpoint of our backend with the best sellers query parameter to retrieve the products displayed here. Product Card component is slightly modified and used to show the best selling products. At last, I refactored and updated the Trending Products component on the Home Page. It was containing only product images. I implemented a foreground that shows the title, price, and rating information while hovering. |
|         Aleyna Kara         | I have pushed Google sign in forward until the first milestone. However, there have been an issue regarding to the fact that a user could not authenticated as well as can be expected. After the exchange of ideas with Aslı Aykan and search through various resources, we have settled on the completion of task by Aslı Aykan while I have left the A-google-signin branch, which currently exists, and worked with other tasks that needed to be fulfilled. Parallel to the topics that have been discussed during the class hours and PSs, I have researched UI and UX design from the rudimentary knowledge to the underlying ideas for the mobile apps, e.g. the how to create a mobile app having better UI and UX design. In order to put what I have learnt into practice, I have tried to add Flutter into our existing project. However, it has been onerous compared to building the mobile app using Flutter from scratch and needed to be made enormous changes in the code and studied by each team member, which might have seen as an extra workload. Despite Flutter, I have added the dependency of the libraries-namely DiscreteScrollView, CircularImageView, CircularIndicator and Picasso- to drive benefit from them in UI and UX design.	Furthermore, I have designed my own ui component by implementing the recycler view adapter with multi view holders -HomeCategoriesAdapter.kt. In fact, there have ben considerable amount of open source project in GitHub but I have gone for customizing my own component from scratch due to fact that they have not only a few number of forks, stars,contributors and so and so forth but also a small community. Starting with the design of the product page, I have implemented three recycler view adapters, namely RecommenderAdapter.kt, CommentAdapter.kt and ImageAdapter.kt, the fragment class with its view model and the layouts both for the fragment and the view holders of the adapters. In spite of the existence of the libraries for the expandable recycler view, I have written the expandable recycler view myself for the best practice. When checking almost all mobile apps out, finding the corresponding place where we search for the information that is intended to be found out can be really cumbersome. With the aim of better UX, I have implemented both info and comment button which are able to scroll directly to the details section and review section of the page respectively. The fact that images of a product stays at the top while a user is able to scroll, read reviews and details within the section lying under the images is one more additional nuance that bear fruits in UX design and the uniqueness of the project because a user has not scroll to the top of the product while comparing the either details and reviews of the product with its images in these use cases. I have also design the home page from scratch by creating 5 recycler view adapters including the layouts for their view holders. I have created space generator and examined post at the website of the  material design in order to design card_editor_pick.xml whose design is commonly used in the today’s trending apps. For the consistency in the design, I have changed some details, e.g button style, colors, which have been previously implemented while I have redesigned the profile page and cart page. During the design of the profile page, I have used the circular image view component and updated the necessary places in ProfileFragment.kt. For the cart page, I have redesigned fragment_cart.xml and product_card.xml and also I have updated CartAdapter.kt, CartViewModel.kt and CartFragment.kt according to the new layouts. As a result of the navigation, same addresses and credit cards of the user have been listed according to how many times a user had navigated. To handle the this bug, I have implemented fragment_order.xml from scratch and added two recycler views, namely OrderAddressAdapter.kt and CreditCardAdapter.kt with their implementation of view holders, namely card_credit_card.xml and and card_address.xml. Also, I have also created an animation called  ripple_effect_outlined.xml. In conclusion, I have followed MVVM pattern and used data binding  in each work for the Milestone 1. Considering changes in the definition of functions in GetflixApiService.kt, I have implemented the necessary functions getting request to the endpoints from the back end within the classes I have worked on. Last but not least, I have reviewed nearly all pull requests.    |
|         Aslı Aykan          | After Milestone 1, I firstly dealt with the navigation and toolbar with back button issues which should be handled properly for the project to continue. Additionally, I added all the remaining endpoint functions from Milestone 1 (except register). According to the feedback, I decided to add a switch language button on the login page -for English and Turkish-, which works for all button/title names & dialog strings. I refactored the SubCategoryFragment to make it a grid layout, then added the filter and sort options on it. I created the FilterOptionsFragment from scratch (with a price range, rating, brands, and vendors options). I made research about the MaterialDialog library to use it on our app with different dialog types for a better and realistic user experience. After the research, I added three types of dialog builder functions on Utils.kt which are for confirmation, information and success, then used them to confirm log out and give warning on false login attempt. I continued to add them wherever they are necessary as the project progressed, and I also handled the necessary navigations after the dialog is closed. For a better user experience, I also made research about fragment animations and added 4 animation resource files, then used them on some of the navigations, as many e-commerce apps use. I added the app icon, which is our logo. After the new endpoints are created, I created more than 40 data classes from scratch and updated some of the existing classes. For the vendor option, I redesigned the toolbar and bottom navigation bar, and created 5 fragments with their initial design and necessary viewmodels from scratch which are VendorHomeFragment, VendorProfileFragment, MessagesFragment, VendorOrdersFragment and UpdateProductFragment. For these fragments, I created 3 adapters which are VendorOrdersAdapter, VendorHomeBrandsAdapter and VendorHomeProductsAdapter. I created the product layout and brand layout for vendor, but I tried to use a similar product layout as in customer option. I added the remember me checkbox to the login page which saves the previous user data for login. I refactored the login endpoint to fetch the user object and its type. I examined the Aleyna’s code for Google sign in and made some improvements on it, but we postponed its backend connection to the Milestone 3. I added a transparent loading animation for a better user experience, which is visible while fetching the API data. I added all the endpoints functions(more than 20) with their necessary mutable live datas that we decided to use for Milestone 2 and moved them to their corresponding view models. Except for the home and product page related endpoints, I also connected all the endpoint functions with the buttons & related layouts. I created UpdateAddressFragment and UpdateCreditCardFragment from scratch. I created 3 SwipeToDelete classes for delete endpoints. I improved the design of AddAddressFragment, AddCreditCardFragment, AddressFragment and BankAccountFragment. I merged all the commits for Android while also resolving all the conflicts. I reviewed all of the pull requests for Android and solved not only my bugs but also some bugs of my friends’ while reviewing. I gave importance to the structure and readability of the project, so I created necessary folders, refactored the code for indentation, removed unnecessary code&mock data and renamed many classes&folders when necessary as the project progressed.                                                             |
|         Burak Çetin         | Implemented search/products, search/vendors, search/brands endpoints. Helped with changes to database models that were required for these endpoints. |
|         Furkan Nane         | Changed the product detail endpoint according to the needs, changed the database according to the needs, implemented the endpoints for getting categories and their subcategories, getting orders of a vendor, and setting order status.                                                            |
|        Hande Şirikçi        | Implemented the order completion functionality by choosing payment and address options, designed a user friendly credit card form which shows the credit card while user types the fields of it. Designed and implemented adding address page. Implemented the improved version of the profile page by adding user information sections which are: Personal Info, Bank Account Info, Orders Info and Address Info. Implemented all fragments for each info page. For bank accounts and address pages, implemented adding and editing functionalities by adding floating action buttons. Also added functionalities for user to add new cart or address while making payment. Orders page designed and implemented as dynamically updatable according to orders added and delivered to user.  Redesigned and implemented the horizontal product cart view and vertical product cart view in order to show elements properly. Implemented the adapter and view model of the subcategory page.  Reviewed most of the pull requests and created related issues before creating the pr of a specified task. Attended all meetings both as a whole team and Android team.|
| Mehdi Saffar (Communicator) | Help design the new homepage, product page and checkout page, change layout of homepage (move search bar to header, move category bar under nav bar), work on product header (image gallery, product details, add to list component), integrate all product page components into one single coherent page, meet with backend to fix inconsistencies in endpoint structure and json results, meet with Burak Çetin to decide on search products/vendor/brands endpoint, meet with Furkan Nane to end the confusion related to static/dynamic categories/subcategories, make search endpoint work with backend, help fix product cart style issues related to overflow, add mock proxy for requests so that we can implement features easily without depending on backend, make some frontend routes only accesible to specifc user types, fix race condition between init and other api calls that depend on it, implement a better token management solution, add loading splash while initing, work with Bekir Yıldırım on the necessary CI/CD changes required to make email verification work, build orders components with Özdeniz Dolu, integrate add review PR, Özdeniz Dolu and I had to take upon ourselves to finish the profile page PR and best sellers PR since we noticed no activity from its author, do frequent meetings with frontend team to review code or help with issues and review pretty much all the frontend PRs and a couple backend PRs until requested changes are made and get merged. |
|      Mehmet Umut Öksüz      |I am a member of backend team, my all code work I explained is regarding backend side of our project. I have implemented reviewing system for both products and vendors. In our application, customers can only review products that they've bought before and vendors that they have bought a product from. To achieve this, helper functions are created. Reviews can be added deleted and filtered by products and vendors. For vendors, I have implemented login and signup endpoints, vendors are required to provide an address additionally when registering, I also needed to interact with address tables. I have implemented vendor product management endpoints. Vendors can add products to their shop, update and delete their products. Since vendor can add images to product, mechanism to store images at backend and provide images to fronend are created. In last days, due to a database change, almost half of our unit tests started crashing, I have fixed all of them. Unit tests are written for all endpoints created by me. And I have reviewed almost all pull requests of the backend team. For all endpoints I have implemented, input validation is created. |
|      Ömer Faruk Deniz       |For this milestone, I have implemented new endpoints, and refactored the ones from Milestone 1 bringing all of them into the same coding and commenting convention. When it comes to new features, I implemented Card and Address endpoints for 5 request types(get, get all, post, put, delete) and implemented the Shopping Cart Item endpoint from scratch to make it compatible for the new convention so it is expanded from supporting 2 request types(get all, post) to 5 request types(get, get all, post, put, delete). I reimplemented the ProductResponseSerializer to make it compatible for the new requests of the frontend team. I made security improvements to all of the endpoints I have implemented from the beginning of the semester. At the end, I opened new PR's for commenting and refactoring all of my endpoints in great detail. All of my endpoints have unit tests for each request type and they are also detailly commented. I actively participated in the meetings and PR's of the backend team.|
|        Özdeniz Dolu         | I have created the checkout page and all the components in it. In detail, it contains a credit card section, address section, a terms and conditions and a price summary section with a checkout button. In the credit card section, I have implemented list credit cards, edit credit card info, add a new card, delete a card features. All of which have been animated using a third party React library for better user experience. Similarly in the address section, I have implemented list addresses, edit address info, add a new address and delete an address features. Then, I finished the page by adding terms and conditions, price summary box, checkout button and full backend integration. All throughout the checkout page implementation process, I was in communication with Mehdi Saffar, Ömer Faruk Deniz and Bekir Yıldırım.  After this page, Mehdi and I have created the component that shows past orders to the customer. It allows features such as show past orders, cancel an order, show order status etc. Other than these, I have reviewed a lot of PRs related to my team. There were many refactoring & bug fixing pull requests in which I did not directly written a lot of code but have commented and reviewed on what they are doing. We have had long online meeting sessions with Mehdi in which we have worked on many different aspects of the project, overdue features, bugs, new components. Out of those long meetings: We have decided to use Mock Service Worker to mock frontend data in case backend is not ready or testing purposes. We have completed two components that was assigned to Furkan Varol but never completed until 1 day left to the milestone 2 presentation. He has some code in those pages but it was far from finished so we had to finish it. Those components are horizontal product list that shows "best sellers in a category" and profile details page for customers which contains my addresses, my cards, my profile details etc. We have fixed a lot of buggy stuff and improved many aspects of the frontend aesthetically. All of the above changes are scattered throughout many issues and PRs. |
|       Abdullah Yıldız       | I have refactored the Product Card component to reflect the changes in our database modal fields. Also, redesigned the product card component to solve bugs like overflowing price and spoiling layout, to add new functionality such as discounted price, fixed-sized image and to create more modern-looking component.<br/>I have created User Reviews component to display the comment, the date of the comment, rating and the name of commenter. Pagination module is also implemented to show certain size of reviews. Later, I removed the pagination since backend decided to implement pagination in Milestone 3.<br />I have refactored the Shopping Cart page, changed the file structure, fixed the bugs resulting from database changes. I have rewritten the endpoints and backend calls of update, delete and add operations of cart items. I have worked for new shopping cart displaying when hovered on shopping cart icon in header. However, I could not finish it and leave it to Milestone 3.<br/>I have worked in Email Verification with Bekir from backend. We have brainstormed about the flow concerning about the UX, created two scenarios and designed the one which suits our requirements. I have created verification page to display the response from BE. I have put a 'Send verification email' button in the profile page and shown appropriate notifications.<br/>I have requested backend to add new 'is_verified' field in the customer model. Then, arranged '/init' and '/login' endpoints to set this new field. I have created an alert prompting the unverified users to verify their profile, arranged the alert and button in profile to not show when customer is verified.<br/>I have solved some bugs in the application like 'not entering the shopping cart after logging in' and 'not entering categories' <br/>I have reviewed Pull Requests #312, #298, #257, #239, #227 |
|     Murat Can Bayraktar     | I have designed the Product Page as XML file. Later, my design is changed with a modern design.                          |
|       Bekir Yıldırım        | I have implemented checkout endpoints. By this endpoints, customer can see checkout details, give order and also cancel order. In our design, non-verified user cannot pass payment page. With the Furkan Nane, we have changed database table that the result in adding order table and removing some fields rom purchase table. So, I have implemented non-verified user check. To test my endpoints, I have created CheckoutTest TestCase.<br/>I have worked in Email Verification with Abdullah Yıldız from frontend. We have brainstormed about the flow concerning about the UX, created two scenarios and designed the one which suits our requirements. According to our design, I have implemented two endpoints to verify email. I researched how to send email in Django. I put the required email_backend, email_host, ssl, tls etc. values in the settings.py. I have created new Gmail account to send verification mail. Each verification mail includes html templates and url which contains token expired two days. To create the token, I wrote helper functions. With the help of Mehdi Saffar, we put necessary our gmail account information in CI/CD side.<br/> Finally, I have implemented customer order. To return all orders of one customer properly, I have wrote serializer and also to make showing price easier for the frontend team, response contains total prices.                                                             |

# 12 - Each team member should explain the unit tests committed by him/her by referring to the commit SHA 

### Mehmet Umut Öksüz
1. Commit SHA: 17d4633a0cf52a5d1e0697dcf009203f7583fe08
- 2 tests for vendor signup, one with a valid request and one with a missing address field at the request body. 
- 4 tests for vendor managing products.
  - Adding a valid product to system
  - Updating product with a valid request
  - Trying to update other vendor's product (expected to fail and return 403 FORBIDDEN)
  - Deleting a product

2. Commit SHA: 76f7dae9686bae29856b75c9f9cc1bfa7966d5e7
- Tests for reviewing system
  - Adding a review to a previously purchased product (expected to return successful)
  - Adding a review to a product that is not purchased (expected to return insuccessful)
  - Adding multiple reviews to a previously purchased product (expected to return insuccessful)(Same customer can review a product only once)
  - Adding a review to a vendor purchased from (expected to return successful)
  - Adding a review to a vendor not purchsed from (expected to return insuccessful)
  - Adding multiple reviews to a vendor purchased from (expected to return insuccessful) (Same customer can review a vendor only once)
  - Deleting a review owned by user (expected to return successful)

### Burak Çetin
1. Commit SHA: 40bb9b4eefe78139b60377f948da9fedcfa81fa1
- Tests for search endpoints under the tags 'search' and 'search/<endpoint>' for each endpoint
  - For products:
    - Check if all products are returned under no filtering
    - Check subcategory filtering
    - Check brand filtering
    - Check sorting order
  - For brands:
    - Check if all brands are returned under no filtering
    - Check subcategory filtering
  - For vendors:
    - Check if all vendors are returned under no filtering
    - Check subcategory filtering
    - Check brand filtering

### Bekir Yıldırım
1. Commit SHA: cbde99642a7e6d22ba3d435339f9459e5d5e3862
2. Commit SHA: 6e54a426f5bca60723c4164fb0c659d36da10047
- Tests for checkout and customer order
    - Check checkout summary prices
    - Check non-verified user behaviour for payment
    - Check payment endpoint 
    - Check cancel order enpoint
    - Check purchase table not includes deleted product
    - Check customer order enpoint

### Ömer Faruk Deniz
1. Commit SHA: 5ca71df06dbd8fc7b537a2bd556fada161f58bc2

- 5 tests for all of the Address operations: GET, GET ALL, POST, PUT, DELETE
- 5 tests for all of the Card operations: GET, GET ALL, POST, PUT, DELETE
- 5 tests for all of the Shopping Cart Item operations: GET, GET ALL, POST, PUT, DELETE

2. Commit SHA: b25d614fe213e480f1adc832953caec2b7cb83ac

- Added detailed comments for the Address endpoint
3. Commit SHA: ba7f715f41e6329f8419925e9fdda30ed7c1e6aa
- Added detailed comments for the Card endpoint

4. Commit SHA: 853a39d3364a8685536d1f108da14f305a89a5a1
- Added detailed comments for the Shopping Cart Item endpoint

