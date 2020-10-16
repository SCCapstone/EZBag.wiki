### SPA Traditional or Mix?
We will create two separate SPAs. The customer-facing portion of our project, where customers can scan items, checkout and pay, etc., will be its own SPA. The business-facing portion of our project, where employees and store-owners can create an account (on-boarding), login, view sales dashboard and live carts, will be another, separate SPA. Our reasoning here is that separation of business and customer concerns into separate SPAs will lead to better development practices (e.g. we can make changes to the customer-facing SPA without needing to update the build for the business-facing SPA). 

---

### Implemented URLs
* API URLs:
   * /cart (Cart Route)
   * /info (Customer info route)
   * /event (Event Route)
   * /ping
   * /product (Product route)
   * /lookup (Product query route)
   * /login (Business login)
   * /search (Search route)
   * /businessCarts (Gets recent carts from customers)
   * /cartVerify (Business cart verification route)
* View URLs:
   * Customer SPA
      * /customer.html
         * Front end for mobile web app, main view used to navigate to other views
      * /scanner
         * Product scanner view, allows users to scan products and add to cart
      * /checkout
         * Checkout view, allows users to checkout cart and make payments
      * /completedCheckout
         * Completed checkout view, shows user a receipt and gives options to have receipt sent to user
      * /search
         * Product search page for finding products by name in the store and adding them to the cart
   * Business SPA
      * /business.html
         * Front end for mobile web app, main view used to navigate to other views. Starting view is log in
      * /dashboard
         * Main view for business, allows user to navigate to insight view and cart verification view
      * /verification
         * Cart verification view used by business employees to verify the contents of a customer cart, after payment, before exiting the store
      * /sales
         * Dashboard for viewing insights into how many customers are using the EZBag app and sales information


---


### [REST API Documentation](https://github.com/SCCapstone/EZBag/wiki/REST-API-Documentation)

---


### Web App Views
#### 1. Scanner View
 
<img src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/1.png" width="20%">
 
___
 
#### 2. Product Card View
<img src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/2.png" width="20%">
 
___
 
#### 3. Cart Checkout View
 
<img src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/3.png" width="20%">
 
___
 
#### 4. Completed Checkout View
 
<img src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/4.png" width="20%">
 
___
 
#### 5. Product search functionality
 
<img src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/5.png" width="20%">
 
___
 
#### 6. Business owner / employee login (to access live checkout and/or sales dashboards)
 
<img src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/6.png" width="20%">
 
_
 
#### 7. Business Home View
 
<img src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/7.png" width="20%">
 
___
 
#### 8. Business Sales Dashboard View
<img src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/8.png" width="20%">
 
___
 
#### 9. Live Customer Checkout View
<img src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/9.png" width="20%">
 
___
 
#### 10. Cart Verification View
<img src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/10.png" width="20%">
 
___
 
#### 11. New Business Onboarding View
<img src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/11.png" width="20%">
 
___
 
 
#### 12. New Business Onboarding Confirmation View
<img src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/12.png" width="20%">
 
___


