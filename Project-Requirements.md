Welcome to the gshopper wiki!
# Team Notes

## General
- What are we selling?

## User Interface
- Semantic UI: https://semantic-ui.com/

## Components
- Product
  - name
  - price
  - category
  - description
  - photo
  - in stock
  - LINK:reviews
- Review
  - stars
  - content
  - LINK:User
  - LINK:Product
- User
  - cart
- Order
  - status (created, processing )
  - date/time of creation
  - items
    - quantity
    - subtotal
    - product url
- Category
  -


## Requirements
### Unauthenticated Users
#### Products
- ...view the full list of products (the product catalog), so that I can see everything that's available
- ...refine product listings by category, so that I can narrow down my choices to see only the types of items I'm interested in
- ...search product listings, so that I can find specific products I want by name
- ...view the details for an inidivdual product (including product descriptions, photos and reviews), so that I can determine whether that particular item fits my needs
#### Cart
- ...add items to my cart from the product listing or product detail pages, so that I can purchase them later
- ...remove items from my cart, in case I decide I don't want an item anymore
- ...edit/remove quantities of items in the cart, in case I decide I want more or less of a particular item
- ...refresh the page and have the cart persist, so that I don't lose my work (you may use sessionStorage, localStorage, cookies or JWT for this)
- ...be able to log in to my account and continue editing that same cart, so that I don't lose any progress I made before I logged in
#### Checkout
- ...purchase items in the cart, so that I can get the items I want
- ...specify a shipping address and email address when I checkout, so that the items can arrive at the right place
- ...receive a confirmation email after I checkout, so that I know my order is being looked at
- ...receive a notification email when the order ships, and then when the order is delivered, so that I can stay up to date on when my order will arrive
#### Account Management
- ...be able to create an account, so that I can perform activities like leaving reviews
- ...be able to login with either Google or Facebook, so that I don't need to remember a new password to have an account

### Authenticated Users
#### Account Management
- ...be able to log out, so that someone else can't just come along and use my account
- ...view my list of previous orders, so that I can find and individual order I made in the past and review it
- ...view the details of a past order, including...
  - current order status
  - items with quantity and subtotal
  - link to original product detail page
  - date/time order was created
    - so I can remember exactly what I ordered when
### Reviews
- ...be able to leave reviews for products (including text and a 5-star rating), so that I can share my experiences with other visitors

### Admin Users
#### Product Management
- ...create and edit products with name, description, price and one or more photos, so that visitors can see the latest info on what we have to offer
- ...create categories for items, so that users can continue to have useful filters as our inventory grows in variety
- ...add/remove categories from items, so that users will see them when they refine their searches
  - Acceptance Criteria: items must have multiple categories
- ...manage the availability of a product, so that users will know whether or not they can purchase that product
  - Acceptance Criteria: If a product is no longer available, users will not see it while browsing, but they can view the product detail page if they've ordered it previously or have a direct link. On that product detail page, it should say "Currently Unavailable"

...

