## **HTML**
* GET StaticPagesController#root

## **API**

**Campaigns**
* Post /api/campaigns - Create new campaign
* Delete /api/campaigns/:id - Delete campaign
* Get api/campaigns - Show multiple campaigns
* Get api/campaigns/:id - Show one specific campaign
* Put api/campaigns/:id - Edit campaign

**Perks**
* Post /api/perks - Create new perk
* Delete /api/perks/:id - Delete perk
* Get api/campaigns/:id/perks - Show all perks for that campaign
* Put api/perks/:id - Edit perk

**Payments?**
* New /api/campaign/:id/payments - Enter payment information page
* Post /api/payments - Make payment

**Users**
* Post /api/users - Signup as a new user
* Get /api/user/:id - Obtain all of that user's saved information for populating in profile

**Session**
* Post /api/session - log in user
* Delete /api/session - log out user

