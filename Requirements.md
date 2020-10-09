## Requirements listed below in descending order of importance (User Experience Flow Order)

### 1. Scanner View

<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/1.png" width="20%">

1.1 [User can scan product barcode](https://github.com/SCCapstone/EZBag/issues/18)<br>
1.2 [User can go to checkout cart view](https://github.com/SCCapstone/EZBag/issues/20)<br>
1.3 [View the subtotal of the cart](https://github.com/SCCapstone/EZBag/issues/24)

<br clear="left"/>

___

### 2. Product Card View
<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/2.png" width="20%">

2.1 [User can hide card view](https://github.com/SCCapstone/EZBag/issues/26) <br>
2.2 [User can increment / decrement product quantity count](https://github.com/SCCapstone/EZBag/issues/27) <br>
2.3 [Can confirm product addition to cart](https://github.com/SCCapstone/EZBag/issues/28) <br>
<blockquote>
2.3.1 Store added product in browser local storage / cookies
</blockquote>

<br clear="left"/>

___

### 3. Cart Checkout View

<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/3.png" width="20%">

3.1 [Display list of scanned products](https://github.com/SCCapstone/EZBag/issues/29)
<blockquote>
3.1.1 Front-end framework for generating list given list of items with attributes {name, cost, quantity}<br>
3.1.2 Query local storage for product list<br>
3.1.3 Generate list from resulting query
</blockquote>

3.2 [Display the total cost of items in the cart](https://github.com/SCCapstone/EZBag/issues/30)
<blockquote>
3.2.1 Query local storage for total cost<br>
3.2.2 Display total cost from query
</blockquote>

3.3 [Checkout and pay for cart](https://github.com/SCCapstone/EZBag/issues/31)
<blockquote>
3.3.1 Submit cart object to server to calculate price for payment methods (Apple Pay / Google Pay)
</blockquote>
<br clear="left"/>

___

### 4. Completed Checkout View

<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/4.png" width="20%">

4.1 [Display unique cart ID](https://github.com/SCCapstone/EZBag/issues/19)<br>
4.2 [User can enter email or phone number to receive a digital receipt](https://github.com/SCCapstone/EZBag/issues/21)<br>
4.3 [Send SMS functionality [connect to SMS / messaging API]](https://github.com/SCCapstone/EZBag/issues/22)<br>
4.4 [Send email functionality [connect to SMTP server]](https://github.com/SCCapstone/EZBag/issues/23)<br>
4.5 [Add contact info and customer cart to database](https://github.com/SCCapstone/EZBag/issues/25)

<br clear="left"/>

___

### 5. Product search functionality

<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/5.png" width="20%">

5.1 [User can search for a product using the search bar](https://github.com/SCCapstone/EZBag/issues/37)<br>
5.2 [Display items that correlate to the user’s search](https://github.com/SCCapstone/EZBag/issues/41)<br>
5.3 [User can select item in search and add it to your cart](https://github.com/SCCapstone/EZBag/issues/42)<br>

<br clear="left"/>

___

### 6. Business owner / employee login (to access live checkout and/or sales dashboards)

<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/6.png" width="20%">

6.1 [Business owners and employees can login in to see live checkout and sales dashboard](https://github.com/SCCapstone/EZBag/issues/44)<br>


<br clear="left"/>

___

### 7. Business Logged In View

<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/7.png" width="20%">

7.1 [Once logged in, the employee / business owner can go click the “Sales Dashboard” or “Cart Verification” buttons to go to the respective view](https://github.com/SCCapstone/EZBag/issues/47)<br>
<br clear="left"/>

___

### 8. Business Sales Dashboard View
<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/8.png" width="20%">

8.1 [Business owners and employees can view the number of customers using EZBag Scan-and-Go over time](https://github.com/SCCapstone/EZBag/issues/46)<br>
8.2 [Business owners and employees can view the number of sales per category, sales per sub-category, net profits, and sales over time.](https://github.com/SCCapstone/EZBag/issues/54)
<br clear="left"/>

___

### 9. Live Customer Checkout View
<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/9.png" width="20%">

9.1 [Employees can see recent customer checkouts through EZBag along with the date and time](https://github.com/SCCapstone/EZBag/issues/45) <br>
9.2 [Green indicates the customer cart was verified (bag checked by clerk upon exiting store)](https://github.com/SCCapstone/EZBag/issues/55)<br>
9.3 [Red indicates the customer cart was not yet verified](https://github.com/SCCapstone/EZBag/issues/56) <br>
9.4 [Employee can tap each cart list item to view the respective cart's verification view](https://github.com/SCCapstone/EZBag/issues/57)<br>

<br clear="left"/>

___

### 10. Cart Verification View
<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/10.png" width="20%">

10.1 [Employee can view the customer cart number, checkout time, cart total, and number of items on the top banner of the view](https://github.com/SCCapstone/EZBag/issues/51)<br>
10.2 [Employee can scroll through customer cart items and their quantity below the banner.](https://github.com/SCCapstone/EZBag/issues/52)<br>
10.3 [Employee can click the "Verify" button to confirm that the customer cart was visually checked before customer left the store. Will bring user back to the live customer checkout view.](https://github.com/SCCapstone/EZBag/issues/53)<br>

<br clear="left"/>

___

### 11. New Business Onboarding View
<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/11.png" width="20%">

11.1 [Business owner / representative of the business can enter name, address, email, and contact phone number to apply for EZBag at their store](https://github.com/SCCapstone/EZBag/issues/49)<br>
11.2 [Can press "Submit" button to complete onboarding application](https://github.com/SCCapstone/EZBag/issues/50)<br>

<br clear="left"/>

___


### 12. New Business Onboarding Confirmation View
<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/12.png" width="20%">

12.1 [Business owner / representative of the business thanked for applying to EZBag and informed that we will contact them (We need to verify each business as real, confirm their store is a good fit, and then input all of their inventory to our system before they may begin using the app)](https://github.com/SCCapstone/EZBag/issues/49)<br>
<br clear="left"/>

___


 