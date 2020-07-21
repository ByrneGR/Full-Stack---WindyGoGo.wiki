

  entities: 
{
    users: 
{
      1: {
        id: 1,
        email: "gbaby@gmail.com",
        campaigns_created: "Dog Shoes", "Kettle Corn for Dummies", "Dragon Ball Z Replicas", "Cheese-flavored Chap Stick"
        campaigns_funded: null
      }

      2: {
        id: 2,
        email: "byrningfire@hotmail.com",
        campaigns_created: "Kitten Mittens"
        campaigns_funded: "Dog Shoes"
      }


    campaigns: {
      18: {
        id: 18,
        title: "Cheese-flavored Chap Stick",
        description: "Soothes cracked lips. Comes in Mozzarella, Goat, and Provolone!"
        duration: 30 days, 
        perk_id: 94, 
        image_url: "https://data.whicdn.com/images/7322777/original.jpg"


    perks: {
      94: {
        id: 94,
        title: "Tour our cheesy factory!",
        description: "See the birthplace of CheezChap on a private tour with our cofounders."
        price: $100,
        retail_price: $101
        quantity_available: 25
        campaign_id: 18      
    },
  },


  ui: {
   tbd
  },


  errors: 
{
    tbd
  },

  session: 
tbd
}