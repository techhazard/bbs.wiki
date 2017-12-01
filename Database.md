# Datamodel
This documunt will describe the datamodel for the new bbs


## Tables
### `users`
this table will contain data about actual users

- unique id (uuid)
- loginnname
- displayname
- password (hashed+salted, ofc)
- some kind of OAuth token for google/fb login?
- active
- canbuyalcohol (?)
- birthdate (optional)
- email (opt, what if mail changes?)

### `products`
this table contains all the individual products

- unique id (sequential)
- active
- name
- stock
- price (whole cents, or do we need smaller?)
- comment
- valid_until/from?

### `purchases`
This contains all the made purchases

- unique id (sequential)
- users.id (who made the purchase, foreign)
- timestamp
- total price

### `purchases_products`
This table is a pivot table for which products are purchased in what 
purchase. The key is formed by the combination of product and purchase.

- purchases.id (foreign)
- products.id (foreign)
- product price (at time of purchase)
- product amount

Probably no need to store subtotal as well, since it can be calculated
(price*amount)
