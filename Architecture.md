### SPA Traditional or Mix?
We will create two separate SPAs. The customer-facing portion of our project, where customers can scan items, checkout and pay, etc., will be its own SPA. The business-facing portion of our project, where employees and store-owners can create an account (on-boarding), login, view sales dashboard and live carts, will be another, separate SPA. Our reasoning here is that separation of business and customer concerns into separate SPAs will lead to better development practices (e.g. we can make changes to the customer-facing SPA without needing to update the build for the business-facing SPA). 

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


### REST API Documentation

* Cart route: POST
   * Url: /cart
   * Input {“barcodes”:[“11111111”, “1111111111111”], barcodeType: [“ean8”, “ean13”], “quantities”: [1, 2], “session”: ”abc”, “businessID”:”1”}
   * Output {“total”:”9.99”,”subtotal”:”8.90”, “tax”: “1.09”}
   * Takes barcodes and quantities as input and returns total and subtotal
* Customer Info Route: POST
   * Url: /info
   * Input {“email”:”abc@def.com”,”phone”:”5557891234”, “businessID”:”1”}
   * Output {“message”:”success”} or {“message”:”failure”}
* Event Route: POST
   * Url: /event
   * Input {“session”:”15386831681”,“type”:”customerScannedItem”,”barcode”:”abc”, “businessID”:”1”}
{“session”:”15386831681”,“type”:”customerAddedItemToCart”,”barcode”:”abc”, “businessID”:”1”} {“session”:”15386831681”,“type”:”customerRemovedItemToCart”,”barcode”:”abc”, “businessID”:”1”}
   * Output {“message”:”success”} or {“message”:”failure”}
   * Ping Route: GET
   * Url: /ping
   * Input “"
   * Output “pong”
   * Product route: POST
   * Url: /product
   * Input {“barcode”:”abc”,”name”:”chip”,”price”:”5.99”,”description”:”good ole chips”, “businessID”:”1”}
   * Output {“message”:”success”} or {“message”:”failure”}
   * Product query route: POST
   * Url: /lookup
   * Input {“barcode”: “1111111111111”, “barcodeType”: “ean13”, “businessID”:”1”}
   * Output {“barcode”:”abc”,”name”:”chip”,”price”:”5.99”,”description”:”good ole chips”, “businessID”:”1”}
   * Product Search: POST
   * Url: /search
   * Input {“query”:”jeff}
   * Output {{{“barcode”:”abc”,”name”:”jeff’s chip”,”price”:”5.99”,”description”:”good ole chips”,“businessID”:”1”}},{{“barcode”:”abd”,”name”:”jeffs cookies”,”price”:”5.99”,”description”:”good ole cookies”, “businessID”:”1”}}}
   * Business Login: POST
   * Url: /login
   * Input: {“username”: “employee1”, “password”: “mystrongpassword”}
   * Output: {“message”: “success”, “token”: “ads2ghaFK9TDasADFbjk”} {“message”:”failure”}
   * Business Get Cart List for Verification: POST
   * Url: /businessCarts
   * Input: {“token”: “ads2ghaFK9TDasADFbjk”}
   * Output {“”}
   * Business Cart Verification: POST
   * Url: /cartVerify
   * Input: {“token”: , “ads2ghaFK9TDasADFbjk”: }
   * Output: {“cartNumbers”: [35, 34, 33, 32], “cartTime”: [1602699192112, 1602699192111, 1602699192109, 1602699192105]}
   * ## Open Endpoints


### Current User related
Each endpoint manipulates or displays information related to the User whose
Token is provided with the request:
* [Show info](user/get.md) : `GET /api/user/`
* [Update info](user/put.md) : `PUT /api/user/`


### Account related
Endpoints for viewing and manipulating the Accounts that the Authenticated User
has permissions to access.
* [Show Accessible Accounts](accounts/get.md) : `GET /api/accounts/`
* [Create Account](accounts/post.md) : `POST /api/accounts/`
* [Show An Account](accounts/pk/get.md) : `GET /api/accounts/:pk/`
* [Update An Account](accounts/pk/put.md) : `PUT /api/accounts/:pk/`
* [Delete An Account](accounts/pk/delete.md) : `DELETE /api/accounts/:pk/`




### Web App Views


### Database Schema
Below is our database schema.  We are using Mongo to construct our database.  It is a document based database schema.
Cart Collection
_id: Varchar |  barcodes: Number | barcodeTypes: Varchar | quantities: Number | businessID: Number | subtotal: Number | session: Number
The Cart collection will store the various items a user scans as they shop as well as the store they are shopping in and the balance of the cart.

```
{
 "_id":"5f698fa8da276d5e59e80ef3",
 "barcodes":[
    "12345678",
    "1111111111111"
 ],
 "barcodeTypes":[
    "ean8",
    "ean13"
 ],
 "quantities":[
    1,
    1
 ],
 "businessID":"1",
 "subtotal":10.99,
 "session":"123234667779493202736282",
 "tax":0.6594,
 "total":11.6494,
 "time":"1600753576145"
}
```
Product Collection
_id: Varchar | barcode: Number | barcodeType: Varchar | name: Varchar | price: Number | description: Varchar | businessID: Number | time: Number
The product collection holds the price and barcode information for a product and links it to a particular business.
```
{
 "_id":"5f66fd980cf2ad3955343c9d",
 "barcode":"9781401953119",
 "barcodeType":"ean13",
 "name":"Becoming Supernatural, How Common People Are Doing The Uncommon",
 "price":8.99,
 "description":"By Dr. Joe Dispenza",
 "businessID":"1",
 "time":"1600585112772"
}
Info Collection
_id: Varchar | email: Varchar | phone: Number | time: Number
The info collection will hold a customer’s contact information. 
 "_id":"5f5db9892585ed27519a387b",
 "email":"blakeedwards823@gmail.com",
 "phone":"8603337654",
 "time":"1599977865352"
}
```
Event Collection
_id: Varchar | type: Varchar | barcode: Number | session: Number | time: Number
The event collection will link a scanned item to a customer and place it in their cart.
```
{
 "_id":"5f698dccda276d5e590a174d",
 "type":"customerScannedItem",
 "barcode":"670433093101",
 "session":"123234667779493202736283",
 "time":"1600753100108"
}
```

### List of Common Queries
* Create 
* Insert
* SELECT 
* Update
* ### [Views](https://github.com/SCCapstone/EZBag/wiki/Requirements)
* Scanner View
* Product Card View
* Cart Checkout View
* Completed Checkout View
* Product Search View
* Business Login View
* Business Home View
* Business Sales Dashboard View
* Live Customer Checkout View
* Cart Verification View
* New Business on-boarding (create account) View
* New Business on-boarding confirmation view 










Services
* Database Service
* Caching Service
* Checkout Service
* Endpoint Test Service


Routes
* POST
* /lookup
* Accepts
   * {“barcode”: “12345678”}
* Returns
   * {“found”: False}
   * {“found”: True, “name”: “product name”, “price”: 10.99, “description”: “this product...”, “brand”: “company x”}


* POST
* /cart
* Accepts
   * {“cart”: [
{“quantity”:”1”, “barcode”:”12345677”},
{“quantity”:”2”, “barcode”:”12345678”},
{“quantity”:”3”, “barcode”:”12345679”}                                              ]}
   * Returns
   * {“subtotal”: 39.13, “tax”: 10.00, “total”:49.13}






   * POST
   * /info
   * Accepts
   * {“phone”: 8888888888, “email”: null}
   * {“phone”: null, “email”: “me@gmail.com”}
   * {“phone”: 8888888888, “email”: “me@gmail.com”}
   * Returns
   * {“phone-valid”: True/False, “email-valid”: null}
   * {“phone-valid”: null, “email-valid”: True/False}


   * POST
   * QR code contains UUID that is used to query this endpoint to confirm products in customer’s cart and verify payment
   * /receipt
   * Accepts
   * {“UUID”: 1234567898765432}
   * Returns
   * {“cart”: [
{“quantity”:”1”, “name”: “product name”, “uri”: “link to image”, “price”: 10.99, “description”: “this product...”, “brand”: “company x”},
{“quantity”:”3”, “name”: “product name”, “uri”: “link to image”, “price”: 10.99, “description”: “this product...”, “brand”: “company x”}],
“total”: 49.13, “paid”: True}
   * {“cart”: [], “total”: null, “paid”: False}


      * POST
      * /event
      * Accepts
      * {“UUID”: 1234567898765432}
      * Returns
      * {“cart”: [
{“quantity”:”1”, “name”: “product name”, “uri”: “link to image”, “price”: 10.99, “description”: “this product...”, “brand”: “company x”},
{“quantity”:”3”, “name”: “product name”, “uri”: “link to image”, “price”: 10.99, “description”: “this product...”, “brand”: “company x”}],
“total”: 49.13, “paid”: True}
      * {“cart”: [], “total”: null, “paid”: False}




         * POST
         * /event
         * Accepts
         * {“UUID”: 1234567898765432}
         * Returns
         * {“cart”: [
{“quantity”:”1”, “name”: “product name”, “uri”: “link to image”, “price”: 10.99, “description”: “this product...”, “brand”: “company x”},
{“quantity”:”3”, “name”: “product name”, “uri”: “link to image”, “price”: 10.99, “description”: “this product...”, “brand”: “company x”}],
“total”: 49.13, “paid”: True}
         * {“cart”: [], “total”: null, “paid”: False}