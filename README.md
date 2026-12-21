### ShipOnline
### Project URL
http://localhost/ShipOnline/shiponline.php

### How to Use the System

•	Open shiponline.php - this is the ShipOnline home page with three links: Registration, Log-In and Administration.
•	New customers: click Registration and complete the form (name, password, confirm password, email, contact phone). On success the system displays a generated customer number - keep a note of it, it is needed to log in.
•	Existing customers: click Log-In and enter your customer number and password. On success you are redirected to the Request page.
•	On the Request page, enter item details (description, weight 1-20kg from the drop-down), pick-up details (address, suburb, preferred date and time) and delivery details (receiver name, address, suburb, state). The pick-up date/time must be at least 24 hours from now and the pick-up time must be between 9:00 and 17:00. On success the system displays your request number and estimated cost, and emails a confirmation to the address used at registration.
•	Administrators: click Administration to look up requests by a chosen request date or pick-up date. Choose the date, select "Request Date" or "Pick-up Date", and press Show. The matching requests are listed in a table, followed by the totals (number of requests and total revenue for a request date; number of requests and total weight for a pick-up date).

### Database
•	Two MySQL tables are used: 
customer (customer number, name, password, email, contact phone) and request (request number, customer number, request date, item description, weight, pick-up address/suburb, pick-up date and time, receiver name, delivery address/suburb/state). 
The exact CREATE TABLE statements are provided in mysql_Table.txt.

### File	Description
  
shiponline.php	
    Home page. Links to Registration, Log-In and Administration.

register.php	
    New customer registration validates input, checks email uniqueness, generates customer number, inserts into the customer table.

login.php	
    Existing customer login: checks customer number/password against the customer table, redirects to request.php on success.

request.php	
    Shipping request form (item, pick-up, delivery details). Validates input, calculates cost, inserts into the request table, and emails a confirmation to the customer.

admin.php	
    Administration page. Retrieves and displays requests by request date or by pick-up date, with totals (count, revenue or weight).

header.php	
    Shared header included on every page; displays the page title and student ID.

mysql_Table.txt	
    MySQL CREATE TABLE statements for the customer and request tables.
