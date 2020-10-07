## Requirements listed below in descending order of importance (User Experience Flow Order)

### 1. Scanner View

<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/1.png">

1.1 [User can scan product barcode](https://github.com/SCCapstone/EZBag/issues/18)</br>
1.2 [User can go to checkout cart view](https://github.com/SCCapstone/EZBag/issues/20)</br>
1.3 [View the subtotal of the cart](https://github.com/SCCapstone/EZBag/issues/24)</br>

<br clear="left"/>

___

### Product Card View
<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/2.png">

1. [User can hide card view](https://github.com/SCCapstone/EZBag/issues/26)
2. [User can increment / decrement product quantity count](https://github.com/SCCapstone/EZBag/issues/27)
3. [Can confirm product addition to cart](https://github.com/SCCapstone/EZBag/issues/28)
<blockquote>    1. Store added product in browser local storage / cookies (to be determined)</blockquote>

<br clear="left"/>

___

### Cart Checkout View

<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/3.png">

1. [Display list of scanned products](https://github.com/SCCapstone/EZBag/issues/29)
<blockquote>
        1. Front-end framework for generating list given list of items with attributes {name, cost, quantity}<br>
        2. Query local storage for product list<br>
        3. Generate list from resulting query
</blockquote>

2. [Display the total cost of items in the cart](https://github.com/SCCapstone/EZBag/issues/30)
<blockquote>
        1. Query local storage for total cost<br>
        2. Display total cost from query
</blockquote>

3. [Checkout and pay for cart](https://github.com/SCCapstone/EZBag/issues/31)
<blockquote>
        1. Submit cart object to server to calculate price for payment methods (Apple Pay / Google Pay)
</blockquote>
<br clear="left"/>

___


### Completed Checkout View

<img align="left" src="https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/4.png">

1. [Display unique cart ID](https://github.com/SCCapstone/EZBag/issues/19)
2. [User can enter email or phone number to receive a digital receipt](https://github.com/SCCapstone/EZBag/issues/21)
3. [Send SMS functionality [connect to SMS / messaging API]](https://github.com/SCCapstone/EZBag/issues/22)
4. [Send email functionality [connect to SMTP server]](https://github.com/SCCapstone/EZBag/issues/23)
5. [Add contact info and customer cart to database](https://github.com/SCCapstone/EZBag/issues/25)

<br clear="left"/>

___

### Additional functionality
1. Product search functionality
2. Live checkout dashboard (for business owner and employees to possibly inspect carts)
3. Business owner / employee login (to access live checkout and/or sales dashboards)
4. New business on-boarding page (business name, address, contact information)

 