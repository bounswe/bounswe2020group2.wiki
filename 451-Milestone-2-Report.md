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

# 11 - A summary of coding work done by each team member

|         Team Member         | Contributions                                                |
| :-------------------------: | :----------------------------------------------------------- |
|       A. Furkan Varol       |                                                              |
|         Aleyna Kara         |                                                              |
|         Aslı Aykan          | After Milestone 1, I firstly dealt with the navigation and toolbar with back button issues which should be handled properly for the project to continue. Additionally, I added all the remaining endpoint functions from Milestone 1 (except register). According to the feedback, I decided to add a switch language button on the login page -for English and Turkish-, which works for all button/title names & dialog strings. I refactored the SubCategoryFragment to make it a grid layout, then added the filter and sort options on it. I created the FilterOptionsFragment from scratch (with a price range, rating, brands, and vendors options). I made research about the MaterialDialog library to use it on our app with different dialog types for a better and realistic user experience. After the research, I added three types of dialog builder functions on Utils.kt which are for confirmation, information and success, then used them to confirm log out and give warning on false login attempt. I continued to add them wherever they are necessary as the project progressed, and I also handled the necessary navigations after the dialog is closed. For a better user experience, I also made research about fragment animations and added 4 animation resource files, then used them on some of the navigations, as many e-commerce apps use. I added the app icon, which is our logo. After the new endpoints are created, I created more than 40 data classes from scratch and updated some of the existing classes. For the vendor option, I redesigned the toolbar and bottom navigation bar, and created 5 fragments with their initial design and necessary viewmodels from scratch which are VendorHomeFragment, VendorProfileFragment, MessagesFragment, VendorOrdersFragment and UpdateProductFragment. For these fragments, I created 3 adapters which are VendorOrdersAdapter, VendorHomeBrandsAdapter and VendorHomeProductsAdapter. I created the product layout and brand layout for vendor, but I tried to use a similar product layout as in customer option. I added the remember me checkbox to the login page which saves the previous user data for login. I refactored the login endpoint to fetch the user object and its type. I examined the Aleyna’s code for Google sign in and made some improvements on it, but we postponed its backend connection to the Milestone 3. I added a transparent loading animation for a better user experience, which is visible while fetching the API data. I added all the endpoints functions(more than 20) with their necessary mutable live datas that we decided to use for Milestone 2 and moved them to their corresponding view models. Except for the home and product page related endpoints, I also connected all the endpoint functions with the buttons & related layouts. I created UpdateAddressFragment and UpdateCreditCardFragment from scratch. I created 3 SwipeToDelete classes for delete endpoints. I improved the design of AddAddressFragment, AddCreditCardFragment, AddressFragment and BankAccountFragment. I merged all the commits for Android while also resolving all the conflicts. I reviewed all of the pull requests for Android and solved not only my bugs but also some bugs of my friends’ while reviewing. I gave importance to the structure and readability of the project, so I created necessary folders, refactored the code for indentation, removed unnecessary code&mock data and renamed many classes&folders when necessary as the project progressed.                                                             |
|         Burak Çetin         | Implemented search/products, search/vendors, search/brands endpoints. Helped with changes to database models that were required for these endpoints. |
|         Furkan Nane         |                                                              |
|        Hande Şirikçi        |                                                              |
| Mehdi Saffar (Communicator) | Help design the new homepage, product page and checkout page, change layout of homepage (move search bar to header, move category bar under nav bar), work on product header (image gallery, product details, add to list component), integrate all product page components into one single coherent page, meet with backend to fix inconsistencies in endpoint structure and json results, meet with Burak Çetin to decide on search products/vendor/brands endpoint, meet with Furkan Nane to end the confusion related to static/dynamic categories/subcategories, make search endpoint work with backend, help fix product cart style issues related to overflow, add mock proxy for requests so that we can implement features easily without depending on backend, make some frontend routes only accesible to specifc user types, fix race condition between init and other api calls that depend on it, implement a better token management solution, add loading splash while initing, work with Bekir Yıldırım on the necessary CI/CD changes required to make email verification work, build orders components with Özdeniz Dolu, integrate add review PR, Özdeniz Dolu and I had to take upon ourselves to finish the profile page PR and best sellers PR since we noticed no activity from its author, do frequent meetings with frontend team to review code or help with issues and review pretty much all the frontend PRs and a couple backend PRs until requested changes are made and get merged. |
|      Mehmet Umut Öksüz      | Implemented reviewing system for both products and vendors. In our application, customers can only review products that they've bought before and vendors that they have bought a product from. So, I needed to write helper functions to check if requesting user have permission to review specified vendor/product. For reviews, create a review, delete a review, get reviews by product and vendor functionalities are provided. Implemented managing product endpoints for vendors. Vendors can add, update, delete their products. Since vendor can add images to his/her product, I have implemented required functionalities for storing images at backend side. I have reviewed almost all pull requests of backend team. I created unit test for all endpoints created by me. In last days, due to a database change, almost half of our unit tests started crashing. I have fixed all of them.                                                   |
|      Ömer Faruk Deniz       |                                                              |
|        Özdeniz Dolu         |                                                              |
|       Abdullah Yıldız       | I have refactored the Product Card component to reflect the changes in our database modal fields. Also, redesigned the product card component to solve bugs like overflowing price and spoiling layout, to add new functionality such as discounted price, fixed-sized image and to create more modern-looking component.<br/>I have created User Reviews component to display the comment, the date of the comment, rating and the name of commenter. Pagination module is also implemented to show certain size of reviews. Later, I removed the pagination since backend decided to implement pagination in Milestone 3.<br />I have refactored the Shopping Cart page, changed the file structure, fixed the bugs resulting from database changes. I have rewritten the endpoints and backend calls of update, delete and add operations of cart items. I have worked for new shopping cart displaying when hovered on shopping cart icon in header. However, I could not finish it and leave it to Milestone 3.<br/>I have worked in Email Verification with Bekir from backend. We have brainstormed about the flow concerning about the UX, created two scenarios and designed the one which suits our requirements. I have created verification page to display the response from BE. I have put a 'Send verification email' button in the profile page and shown appropriate notifications.<br/>I have requested backend to add new 'is_verified' field in the customer model. Then, arranged '/init' and '/login' endpoints to set this new field. I have created an alert prompting the unverified users to verify their profile, arranged the alert and button in profile to not show when customer is verified.<br/>I have solved some bugs in the application like 'not entering the shopping cart after logging in' and 'not entering categories' <br/>I have reviewed Pull Requests #312, #298, #257, #239, #227 |
|     Murat Can Bayraktar     |                                                              |
|       Bekir Yıldırım        |                                                              |

# 12 - Each team member should explain the unit tests committed by him/her by referring to the commit SHA 
