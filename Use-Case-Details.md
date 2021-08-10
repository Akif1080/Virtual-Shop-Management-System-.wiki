# Title: Create Account and Login
## Actor: Customer, Owner, Deliveryman
Scenario:
1. New customer, owner or deliveryman has to create account first to log in.
2. After creating account, customer, owner or deliveryman will have to log in.
3. If anyone already has an account, he will have to log in.
4. Customer can view the log in page.
5. Owner can view the log in page.
6. Deliveryman can view the log in page.
Exception:
1. The server cannot control too many sever request at a time.
2. Too much user at a same time can cause server traffic.
3. User Input error.
4. Incorrect confirmation code.
5. Incorrect email.
6. Incorrect password.
Precondition:
1. Customers have a device with internet connectivity.
2. Owners have a device with internet connectivity.
3. Deliverymen have a device with internet connectivity.
4. Customers, owners and deliverymen already have an account.
5. Customers, owners and deliverymen have minimal and basic knowledge of English language.
6. Customers, owners and deliverymen have internet connection.
7. Customers, owners and deliverymen are familiar with web browsing.
Post condition:
1. Successful: Customers, owners, deliverymen create new account.
2. Successful: Customers, owners, deliverymen login to the site.
3. Unsuccessful: Customers, owners, deliverymen provided the wrong confirmation code or email address or password thus cannot create account or login to the site.
4. Unsuccessful: Customers, owners, deliverymen cannot log in to the site due to network traffic.
5. Unsuccessful: Customers, owners, deliverymen have internet issues.
6. Exception: Redirect the unregistered users to the register page.
 
# Title: Product categories
## Actor: Customer
Scenario:
1. Customer will see an option named “Product Category” where they will be able to see all categories of products.
2. Customers will see an option for searching special offers.
3. Customers will see an option for searching groceries.
4. Customers will see options for searching Fruits and Vegetables, Meat and Fish, Beverages, Home and Cleaning, Pest Control, Baby Care, Pet Care, Beauty Products.
5. Customers will get “Currently Out of Stock” notification for unavailable products.
Exception:
1. The server cannot control too many sever request at a time.
2. Too much user at a same time can cause server traffic.
3. User Input error.
Precondition:
1. Customers have a device with internet connectivity.
2. Customers have minimal and basic knowledge of English language.
3. Customers have internet connection.
4. Customers are familiar with web browsing.
Post condition:
1. Successful: Customers can check the product categories
2. Successful: Customers can check the special offers
3. Unsuccessful: Customers cannot access product categories.
4. Unsuccessful: Customers cannot access to the site due to network traffic.
5. Unsuccessful: Customers have internet issues.
6. Exception: Stay in the same page if possible.
 
# Title: Shopping Time
## Actor: Customer
Scenario:
1. Customer will see an option named “Shopping Time” where they will be able to see time slots for shopping.
2. Customers will see an option for time duration for normal days.
3. Customers will see an option for time duration during shutdown.
4. Customers will see an option for time duration on holidays.
Exception:
1. The server cannot control too many sever request at a time.
2. Too much user at a same time can cause server traffic.
3. User Input error.
Precondition:
1. Customers have a device with internet connectivity.
2. Customers have minimal and basic knowledge of English language.
3. Customers have internet connection.
4. Customers are familiar with web browsing.
Post condition:
1. Successful: Customers can check the shopping timing
2. Successful: Customers can check the time duration for normal days.
3. Successful: Customers can check the time duration during shutdown.
4. Successful: Customers can check the time duration on holidays.
5. Unsuccessful: Customers cannot access shopping timing.
6. Unsuccessful: Customers cannot access to the site due to network traffic.
7. Unsuccessful: Customers have internet issues.
8. Exception: Stay in the same page if possible.
 
# Title: Availability of Products, Due Orders, Order History, Rating and Review of Customers and Deliverymen
## Actor: Owner
Scenario:
1. Owners will see an option named “Availability of Products” to check if any product is available or not.
2. Owners will see an option to check due orders.
3. Owners will see an option to check order history.
4. Owners will see an option to check ratings and reviews history of customers and deliverymen.
 
Exception:
1. The server cannot control too many sever request at a time.
2. Too much user at a same time can cause server traffic.
3. User Input error.
Precondition:
1. Owners have a device with internet connectivity.
2. Owners have minimal and basic knowledge of English language.
3. Owners have internet connection.
4. Owners are familiar with web browsing.
Post condition:
1. Successful: Owners can check the availability of products.
2. Successful: Owners can check the due orders.
3. Successful: Owners can check the order history.
4. Successful: Owners can check the ratings and reviews of customers and deliverymen.
5. Unsuccessful: Owners cannot access the availability of products.
6. Unsuccessful: Owners cannot access to the site due to network traffic.
7. Unsuccessful: Owners have internet issues.
8. Exception: Stay in the same page if possible.
 
# Title: Add, Delete and Update Item
## Actor: Owner
Scenario:
1. Owners will see an option named “Add Items” to add new items.
2. Owners will get “Delete Items” option.
3. Owners will get option to update features.
Exception:
1. The server cannot control too many sever request at a time.
2. Too much user at a same time can cause server traffic.
3. User Input error.
Precondition:
1. Owners have a device with internet connectivity.
2. Owners have minimal and basic knowledge of English language.
3. Owners have internet connection.
4. Owners are familiar with web browsing.
Post condition:
1. Successful: Owners can add items.
2. Successful: Owners can delete items.
3. Successful: Owners can update features
4. Unsuccessful: Owners cannot access the add items, delete items or update option.
5. Unsuccessful: Owners cannot access to the site due to network traffic.
6. Unsuccessful: Owners have internet issues.
7. Exception: Stay in the same page if possible.
 
# Title: Payment Method
## Actor: Customer
Scenario:
1. Customers will see payment method option to choose their desired payment method.
2. Customers will see “Cash on Deliver” option.
3. Customers will see “bKash” option.
4. Customers will see “Credit or Debit Card” option.
5. Customers will see options to fulfill their payment through bkash or cards.
Exception:
1. The server cannot control too many sever request at a time.
2. Too much user at a same time can cause server traffic.
3. User Input error.
4. Incorrect phone number, pin number or total amount.
5. Incorrect card number, expiry date or CVC.
Precondition:
1. Customers have a device with internet connectivity.
2. Customers have minimal and basic knowledge of English language.
3. Customers have internet connection.
4. Customers are familiar with web browsing.
Post condition:
1. Successful: Customers can check the payment methods.
2. Successful: Customers can choose their desired payment method.
3. Unsuccessful: Customers cannot access payment methods.
4. Unsuccessful: Customers cannot access to the site due to network traffic.
5. Unsuccessful: Customers have internet issues.
6. Exception: Stay in the same page if possible.
 
# Title: Pick Nearest Deliveryman
## Actor: Owner
Scenario:
1. Owners will see an option named “Nearest Deliveryman” to check nearest deliveryman.
Exception:
1. The server cannot control too many sever request at a time.
2. Too much user at a same time can cause server traffic.
3. User Input error.
Precondition:
1. Owners have a device with internet connectivity.
2. Owners have minimal and basic knowledge of English language.
3. Owners have internet connection.
4. Owners are familiar with web browsing.
Post condition:
1. Successful: Owners can check nearest deliveryman.
2. Unsuccessful: Owners cannot access nearest deliveryman.
3. Unsuccessful: Owners cannot access to the site due to network traffic.
4. Unsuccessful: Owners have internet issues.
5. Exception: Stay in the same page if possible.
 
# Title: Accept or Cancel Any Order
## Actor: Deliveryman
Scenario:
1. Deliverymen will see option to accept any order.
2. Deliverymen will see option to cancel any order.
Exception:
1. The server cannot control too many sever request at a time.
2. Too much user at a same time can cause server traffic.
3. User Input error.
Precondition:
1. Deliverymen have a device with internet connectivity.
2. Deliverymen have minimal and basic knowledge of English language.
3. Deliverymen have internet connection.
4. Deliverymen are familiar with web browsing.
Post condition:
1. Successful: Deliverymen can accept order.
2. Successful: Deliverymen can cancel order.
3. Unsuccessful: Deliverymen did not get confirmation message.
4. Unsuccessful: Deliverymen cannot access to the site due to network traffic.
5. Unsuccessful: Deliverymen have internet issues.
6. Exception: Stay in the same page if possible.
 
# Title: Order Details
## Actor: Customer
Scenario:
1. Customers will see “Cancel Order” option to cancel their order.
2. Customers will get option to see their order status.
3. Customers will get option to see their order history.
4. Customers will get option to rate the shop and deliveryman.
Exception:
1. The server cannot control too many sever request at a time.
2. Too much user at a same time can cause server traffic.
3. User Input error.
Precondition:
1. Customers have a device with internet connectivity.
2. Customers have minimal and basic knowledge of English language.
3. Customers have internet connection.
4. Customers are familiar with web browsing.
Post condition:
1. Successful: Customers can cancel orders.
2. Successful: Customers can check order status.
3. Successful: Customers can check order history.
4. Successful: Customers can rate shop and deliveryman.
5. Unsuccessful: Customers cannot cancel order, cannot check order status and history, cannot rate deliveryman and shop.
6. Unsuccessful: Customers cannot access to the site due to network traffic.
7. Unsuccessful: Customers have internet issues.
8. Exception: Stay in the same page if possible.
 
# Title: Details of Customer and Deliveryman
## Actor: Customer and Deliveryman
Scenario:
1. Customers will have option to see details of the deliveryman.
2. Deliverymen will have option to see details of the customer.
Exception:
1. The server cannot control too many sever request at a time.
2. Too much user at a same time can cause server traffic.
3. User Input error.
Precondition:
1. Customers have a device with internet connectivity.
2. Deliverymen have a device with internet connectivity.
3. Customers and deliverymen have minimal and basic knowledge of English language.
4. Customers and deliverymen have internet connection.
5. Customers and deliverymen are familiar with web browsing.
Post condition:
1. Successful: Customers can see details of deliveryman.
2. Successful: Deliverymen can see details of customer.
3. Unsuccessful: Customers or deliverymen cannot see each other’s details.
4. Unsuccessful: Customers or deliverymen cannot access to the site due to network traffic.
5. Unsuccessful: Customers or deliverymen have internet issues.
6. Exception: Stay in the same page if possible.
 
# Title: Log Out
## Actor: Customer, Owner, Deliveryman
Scenario:
1. Customers, owners or deliverymen will see an option to log out from the site.
Exception:
1. The server cannot control too many sever request at a time.
2. Too much user at a same time can cause server traffic.
3. User Input error.
Precondition:
1. Customers have a device with internet connectivity.
2. Owners have a device with internet connectivity.
3. Deliverymen have a device with internet connectivity.
4. Customers, owners and deliverymen have minimal and basic knowledge of English language.
5. Customers, owners and deliverymen have internet connection.
6. Customers, owners and deliverymen are familiar with web browsing.
Post condition:
1. Successful: Customers, owners, deliverymen can log out.
2. Unsuccessful: Customers, owners, deliverymen cannot log out.
3. Unsuccessful: Customers, owners, deliverymen cannot log out from the site due to network traffic.
4. Unsuccessful: Customers, owners, deliverymen have internet issues.
5. Exception: Stay in the same page if possible.
 
 
 
 