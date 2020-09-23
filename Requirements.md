- Add all the proof-of-concept Issues to your GitHub Issues with label:enhancement, milestone:Proof Of Concept. These are what you will implement by the end of this semester. We will discuss these in our next meeting and come to an agreement (I might add/delete some of them).
- list all the features of your app in roughly the order in which you think they need to be implemented.



Requirements:
1. Scanner view</br>
    1. User can scan product barcode
    2. User can go to checkout cart view
    3. View the subtotal of your cart
2. Product card view
  2.1 User can hide card view
  2.2 User can increment / decrement product quantity count
  2.3 Can confirm product addition to cart
    2.3.1 Store added product in browser local storage / cookies (to be determined)
3. Checkout cart view
  3.1 View list of scanned products (name, cost, quantity)
    3.1.1 Query local storage for product list
  3.2 See the total cost of the items in their cart
    3.2.1 Query local storage for total cart cost 
  3.3 Checkout and pay for cart
    3.3.1 Submit cart object to server to calculate price for payment methods (Apple Pay / Google Pay)
4. Checkout view
  4.1 User is displayed with unique cart ID
  4.2 User can enter email or phone number to receive a digital receipt
  4.3 Send SMS functionality (connect to SMS / messaging API)
  4.4 Send email functionality (connect to SMTP server)
  4.5 Server adds contact info and customer cart to database
