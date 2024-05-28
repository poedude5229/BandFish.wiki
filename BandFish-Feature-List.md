## Please view the [User Stories page](https://github.com/poedude5229/BandFish/wiki/User-Stories) for a full outline of the features of this website. 
### Landing Page
 - Users can view all products. (READ)

### Profile Features
 - Authed users can create Products. This involves uploading mp3 files and a cover image for the collection they belong in. **(CREATE)**
 - Authed users can delete Products that belong to them. **(DELETE)**
 - Authed users can update details of Products that belong to them **(UPDATE)**
 - Authed users can view all Products that belong to them **(READ)**

### Reviews
 - Users can view all reviews on a Product (READ)
 - Authed users can review a Product they have not themselves created (CREATE)
 - Authed users can update a review they have written (UPDATE)
 - Authed users can delete a review that belongs to them (DELETE)

### Cart
 - Authed users can view all items in their cart (READ)
 - Authed users can add a product to their cart if they are not the original creator of that content (CREATE/UPDATE)
 - Authed users can remove products from their cart (DELETE)
 - Authed users can perform a checkout which is technically a DELETE action as doing so removes all the items from their cart, however this also UPDATES their profile page with products that they have "checked out" and CREATES entries in a join table


### Wishlist
 - Authed users can view all the items in their wishlist (READ)
 - Authed users can add items to their wishlist (CREATE)
 - Authed users can delete items from their wishlist (DELETE). 
 - Checking out an item that may be in their wishlist should also DELETE an item from their wishlist and UPDATE their Profile page with that item being flagged as "Purchased" and therefore able to be streamed