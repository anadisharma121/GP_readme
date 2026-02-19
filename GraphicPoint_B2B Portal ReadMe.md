# Introduction
- Graphic point is a large format printing company based in Ashford, Kent, UK. 
- They are in need of making an online portal to let their customers purchase online without having to call them. This way the customer can view the product and check prices on the go. 
- As this based in the UK and supply products only to nearby destinations we'll be focusing on creating the portal UK specific (spellings and currency).
> **Important** - Graphic Point wants the portal to be user-specific
    By user-specific, we mean user from a different Company (Graphic Point's customer) see products specific to their respective Company only. 
- For now we are only focusing on signages which has 619 signages across 13 categories. Graphic Point would be growing this online portal to add products beyond Signages to Banners, Pull up banners, Merchandise (stationary etc)
- The signage which go the online portal are printed in variety of materials(substrate) such as 
    - 3MM Foamex
    - 1 mm Foamex	
    - 4mm Correx	
    - Self adhesive vinyl	
    - Aluminium Composite with Channel
    - Aluminium Composite with Drill Holes
    - Aluminium Composite Without Drill Holes	
    - PVC Banner	
    - PVC Banner Mesh
- Each for these materials (substrate) have a different cost, hence the final product cost would be different if signs are printed with different materials. 
- As this an online portal, Graphic Point would ofcourse want to know who placed the order and whom to deliver? For this Graphic Point needs an Admin login to the online portal. 

# Admin Login
A module in online portal where Graphic Point can check orders, Order status, products (Update product images, cost and description). 
Add and remove users, check users, reset credentials and approval.
~~Reports on number of orders, revenue and analytics.~~ ***Can be done later***
Delivery management - Connect to an external or internal application
Return Policy - As all products are made to order we don't refund on return order.

## Admin Login Features
### Orders
- Who placed the order & From Which Company (To know which logo to print on the signage)
    - How do I know? - User have a specific credentials given by Graphic Point
- What was ordered (Preview and the File Name (to avoid redesigning everytime a customer places a order))
- Order Status (This can be integrated with the courier/Shipping company)

### Payments
- Payments are PO (Purchase Order) based, so Customer can enter their specific PO Number

### Delivery
- To be sent to the delivery address choosen by Customer while placing order. 
*Standard Delivery Charges will be applied*
- Order Confirmation or POD (Proof of delivery)

### Push Notification
- From the order is placed to it is deliver. It is good to have a Email Notification for all steps possible

# Customer Support
# User Login
- Customers can login to the portal using the credentials provided by Graphic Point. (Customers can't register themselves, only Graphic Point can add them as users)
- Once customer logged in, they can view the products (signages) customized to their respective Company. (Products will have the logo of the respective Company printed on them)
- Customers can view the product details such as price, description and material (substrate) options.
- Customers can place an order by selecting the desired product, choosing the material (substrate) and entering the required details such as quantity, delivery address and PO number.
- Customers can view their order history and track the status of their current orders.

## User Login Features
### Product Catalog
- Customers can browse through the product catalog which is categorized into 13 categories of signages.
- Each product will have a detailed description, price and material (substrate) options.
- Customers can select the desired product and choose the material (substrate) to see the final price.

### Order Placement
- Customers can place an order by selecting the desired product, choosing the material (substrate) and entering the required details such as quantity, delivery address and PO number.
- Customers can review their order before confirming the purchase.

### Order History and Tracking
- Customers can view their order history which includes details of past orders such as product name, material (substrate), quantity, price and order status.
- Customers can track the status of their current orders and receive notifications about order updates and delivery status.

# Platform features
### Customer facing features
- The online portal will be built using a web-based platform that is accessible from any device with internet connectivity.
- Customer can filter products based on categories, material (substrate) and price range to easily find the desired product.
- The portal will have a secure payment gateway for processing payments and ensuring the safety of customer information.

### Admin facing features
- A centralized dashboard for Graphic Point to manage products, orders, users and deliveries.
- Admin can update product details such as price, description and images.
- Admin can manage user accounts, including adding new users, resetting credentials and approving access.
- Integration with external applications for delivery management and order tracking.
- Inventory management to keep track of available materials (substrates) and manage stock levels.
