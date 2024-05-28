## Sign Up
 - As an unregistered and unauthorized user, I want to be able to sign up for the website with the sign up form at ```/login```.
   - I want to enter my username, email, password, select my role, and upload a banner and avatar on the sign up form.
   - I should be logged in once the sign up form is successfully completed, so I can seamlessly access the site's functionality.
 - When I enter invalid data on the sign up form,
   - I would like the website to tell me what I did wrong on the signup form, keeping the form populated with my valid entries and displaying error messages where necessary. This way I can try again until I get the form right.

## Log in
 - As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
 - When I'm on the ```/login``` page:
   - I would like to be able to enter my email and password on a clearly laid out form.
   - I would like the website to log me in upon successful completion of the lob-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the log-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

## 1. Products
 - A user, logged in or not, can view all the products available for sale at ```"/"```. These are usually albums, or can be singles OR exclusive podcasts
 - A user that is logged in can upload their own product. They can create an album or a single track, uploading a cover image, an mp3 or a collection of them, and add relevant (meta)data for associated tracks.
 - A user while logged in can update their products, including cover art, metadata for tracks, perchance even add a track to an album. These same actions apply to a podcast or its episodes.
 - A user can also delete tracks from an album, or even delete a whole album. While being quite a large deletion that we hope a user will not utilize for their content enjoyers, users can even delete an entire podcast series.
 - A user, logged in or not, can view the details of a specific product at the url matching its id, ```"/products/:id"```

## 2. Reviews
 - A user, logged in or not, can view all the reviews of a product on the page for its details. The details page is either the page for an album, or the page for a podcast, with the podcast's episode description having the reviews associated as feedback instead. A user should be able to find all the feedback they have left in their Profile page under a feedback tab soon (coming soon).
 - A user while logged in can review an album, or give feedback for a podcast episode. They can 
 - A user when logged in can update their review. A user should be able to find all the feedback they have left in their Profile page under a feedback tab soon (coming soon). This can also be done from a product's details page.
 - A user when logged in should be able to delete a review when viewing the details page for the associated product. This action can also be performed in their Profile page under a feedback tab (coming soon).

## 3. Shopping Cart
 - A user, logged in, can view all the products they have put in their cart.
 - A user that is logged in may add a product to their shopping cart if they have not uploaded that product themselves. (This is a feature meant to combat excessive self-promotion in a real shopping environment)
 - A user when logged in should be able to remove items from their shopping cart. Once an item is in the cart, clicking the **trash** icon will remove the item from their cart. Logging out will clear the user's cart without performing a transaction. 
 - (Items do not need to be added more than once to a shopping cart, as they will have the right to stream content once it is purchased)
 - A user when logged in can checkout items in their shopping cart.
 - (For MVP a user logged in will trip the 'purchased' flag on content they purchase, allowing them to stream content)

## 4. Wishlist
 - A user when logged in can view their Wishlist in their Profile page, ```"/profile/:id/wishlist"``` under the Wishlist heading.
 - A user when logged in can add products to their Wishlist by clicking the "❤️" button on a product's details page. This can only be done if the user is not the owner of content. 
 - A user when logged in can delete products from their Wishlist. This can be done by deselecting the "❤️" button on a product's details page, or by going to their Profile page, and selecting "Delete" on that item in their Wishlist section.

## 4.5. Collection
 - A user when logged in can view their collection in their Profile page, ```"/profile/:id/collection"``` under the collection heading.
 - A user when logged in can add products to their Collection by purchasing the product, adding it to the cart from a product's details page and completing a "transaction". 

## 5. **Bonus**: Search
 - A user will be able to search for Products or artists (content creators). This can be done whether they are logged in or not.
 - A user will be able to view the results of their search

## 6. **Bonus**: Playing music
 - If a user, logged in or not, has not "purchased" content, they can listen to a small sample of it.
 - If a user has "purchased" content they may listen to it by either visiting that product's details page, or navigating to the "Collection" section of their Profile page and streaming it their. Perchance they can download content. I just don't want to actually distribute content I have no rights to