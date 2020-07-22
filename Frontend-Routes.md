* Root
    * App
    * Header bar
    * Main component
        * Recently Viewed Campaigns
        * Categories
        * From the Journal
    * Footer bar
* Front end routes
    *  / 
        * Homepage
    * Login Modal - no link change (LoginForm Component)
    * Signup Modal - no link change - ajax request? (SignupForm Component)
    * /explore
        * CampaignIndex
    * /projects/:campaignName
        * CampaignShow
        * PerkShow
    * /individuals/:userId
        * ProfileComponent
        * CampaignIndex
    * /start-a-campaign
        * CampaignForm
        * PerkForm
    * /campaigns/:campaignId/edit
        * CampaignForm