## Purpose
This is list all the technical discussion and the current system interactions, capabilities  

### Team#15 - Order Fulfilment Service
##### Component : OMS - Order Management System
###### Dated - 01 Jan 2018
* OMS receives the Orders XML from ATG
* Order will be then converted into OMS format in IL and sent to OMS
* Settlement happens after Fraud Check

### Team#01 - Stock Service
##### Component : Stock System
* Stock Receives Reservation/findInventory call from ATG during Checkout
* Stock Service receives initial inventory from various fulfillers (Seller/Supplier/Warehouse - DC
* Initial Inventory Order will be then converted into OMS format in IL and sent to OMS
* Stock publish the inventory availability to ATG on inventory toggle 