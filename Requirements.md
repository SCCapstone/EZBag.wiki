### Ranked Requirements: order in which they need to be completed (User Experience Flow Order)

1. [Scanner view](https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/1.png)
    1. [User can scan product barcode](https://github.com/SCCapstone/EZBag/issues/18)
    2. [User can go to checkout cart view](https://github.com/SCCapstone/EZBag/issues/20)
    3. [View the subtotal of the cart](https://github.com/SCCapstone/EZBag/issues/24)
2. [Product card view](https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/2.png)
    1. [User can hide card view](https://github.com/SCCapstone/EZBag/issues/26)
    2. [User can increment / decrement product quantity count](https://github.com/SCCapstone/EZBag/issues/27)
    3. [Can confirm product addition to cart](https://github.com/SCCapstone/EZBag/issues/28)
        1. Store added product in browser local storage / cookies (to be determined)
3. [Checkout cart view](https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/3.png)
    1. View list of scanned products (name, cost, quantity)
        1. Query local storage for product list
    2. See the total cost of the items in their cart
        1. Query local storage for total cart cost 
    3. Checkout and pay for cart
        1. Submit cart object to server to calculate price for payment methods (Apple Pay / Google Pay)
4. [Checkout view](https://github.com/SCCapstone/EZBag/blob/master/Wiki/Design/3.png)
    1. [Display unique cart ID](https://github.com/SCCapstone/EZBag/issues/19)
    2. [User can enter email or phone number to receive a digital receipt](https://github.com/SCCapstone/EZBag/issues/21)
    3. [Send SMS functionality [connect to SMS / messaging API]](https://github.com/SCCapstone/EZBag/issues/22)
    4. [Send email functionality [connect to SMTP server]](https://github.com/SCCapstone/EZBag/issues/23)
    5. [Add contact info and customer cart to database](https://github.com/SCCapstone/EZBag/issues/25)
