Title: In-store Food-ordering System
Team Member details:
Coco Li
Sirui Wang
Annabella Lee

Description of project: 
In-store food ordering system accepted orders from customers in the store location. Customers are able to pick in store dinning or takeouts based on their needs. Takeouts will add additional fee to the total bill amount at checkout. The menu itself is getting loaded in the system by having a file(.txt) from which the program will read the menu item and store it in the application. Customers are required to select the size of the items on the menu before putting them into the cart, selecting items will increase the total bill amount in the cart. Menu also offers customers the option to search for specific items. Customers can search for specific items using keywords or categories and refine their search with filters for price or rating. After making their selections, they can review their shopping cart, where they have the option to edit or delete items, or reset the entire cart if needed. When ready, customers can proceed to the checkout to complete their purchase. The customers can view their purchase as a summary and choose from several payment options. They can also enter the promo code or coupons for discounts. Once the order is confirmed, the statue of the order and its time taken are shown on the screen and the customers are choose whether to print the receipt or not. After the order is complete, the customers could submit their rating on a 0 to 5 star scale and detailed feedback.

Browse Menu no. 1 use case
Overview: After the main page, clients will be able to see the menu page. In this page, they can see all of the items that are offered in this restaurant. They can choose to search or view item details on this page. The list of items will be grabbed from the text file.
Actor: User/Client of the restaurant
Related UC: Search items and View items are the related UC for this
Pre: The user has to pick takeouts or in store dinning before being transfer to menu

View Item no. 2 use case
Overview: When users are on the menu page, they can select the items they are interested in and view details about the item. The page will provide options to select size and quantity. There are also 2 options: add and return to the menu on the page.
Actor: User/Client of the restaurant
Related UC: Browse menu is related UC for this
Pre: The user has to be on the menu page and select the view item.
Post: The user will see the options to input size and quantity. There are also options to add the item to the shopping cart or return to the menu page.

Add Item no. 3 use case
Overview: When on the item page, the user can select the size of the item. After selecting the size, they can add the item to the shopping cart. It requires the user to select size and quantity. Different sizes correspond to different prices. Thus, it will affect the total bill price.
Actor: User/Client of the restaurant
Related UC: View Item is related UC for this
Pre: The user has to be on the view item page and select a size and input quantity.
Post: After adding the product, it will be reflected in the shopping cart. The user will return to the menu page.


<img width="627" alt="Screen Shot 2024-08-04 at 17 48 09" src="https://github.com/user-attachments/assets/22b74837-e551-4923-a37f-8896629c9faf">
<img width="702" alt="Screen Shot 2024-08-04 at 17 48 17" src="https://github.com/user-attachments/assets/b70bf5ef-7199-4dd4-a3b4-dd1bc5fa87d2">
<img width="768" alt="Screen Shot 2024-08-04 at 17 48 31" src="https://github.com/user-attachments/assets/8d4c99c5-b625-4aed-aaa3-1da5caf741f6">