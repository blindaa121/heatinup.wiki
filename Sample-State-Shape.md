``` javascript

 entities: {
    sneakers: {
      1: {
        id: 1,
        name: "Air Jordan 6 Retro 'Defining Moments' 2020",
        description: "Released in April 2020, the Air Jordan 6 Retro 'Defining Moments' 2020 brings back the 
        classed-up colorway last seen in 2006...",
        release_date: "2020-04-18",
        sku: "CT4954 007",
        brand: "Air Jordan",
        upper material: "Nubuck",
        main color: "Black",
        colorway: "Black/Metallic Gold",
        designer: "Tinker Hatfield"  
        silhouette: "Air Jordan 6",
        technology: "Air", 
        category: "Lifestyle"
      },
      2: {
        id: 2,
        name: "Air Jordan 11 Retro 'Bred' 2019",
        description: "The Air Jordan 11 Retro 'Bred' 2019 brings back an original colorway initially debuted in 
        1995...",
        release_date: "2019-12-14",
        sku: "378037 061",
        brand: "Air Jordan",
        upper material: "Patent Leather",
        main color: "Red",
        colorway: "Black/White/Varsity Red",
        designer: "Tinker Hatfield"  
        silhouette: "Air Jordan 11",
        technology: "Air", 
        category: "Lifestyle"
      },
    },
    listings: {
      23: {
        id: 23,
        sneaker_id: 1,
        size: 10.5,
        price: 350,
        condition: "New"     
      },
      45: {
        id: 45,
        sneaker_id: 2,
        size: 9.0,
        price: 250,
        condition: "New"     
      },
      55: {
        id: 55,
        sneaker_id: 2,
        size: 8.5,
        price: 280,
        condition: "New"
        }     
      },
    users: {
      12: {
        id: 12,
        email: "thelastdance@goat.com"        
      },
      21: {
        id: 21,
        email: "mjthegoat@realones.net"
      },
      36: {
        id: 36,
        email: "mixteam@wetball.org"
      }
    },
    shoppingCart: {
      1: {
        userID: 23,
        listingID: 42,
      },
      2: {
        userID: 24,
        listingID: 45,
      },
      3: {
        userID: 12,
        listingID: 21,
      }
      4: {
        userID: 36,
        listingID: 28,
      }
      5: {
        userID: 19,
        listingID: 93,
      }
    }
  },
  session: { currentUserId: 23 },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination. Please try again."]
  }
}
