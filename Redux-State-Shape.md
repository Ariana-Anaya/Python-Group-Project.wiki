{
  users: {
    1: {
      id: 1,
      username: "DemoUser",
      email: "demo@yelp.io",
      review_ids: [1, 3]
    },
    2: {
      id: 2,
      username: "JaneDoe",
      email: "jane@example.com",
      review_ids: [2]
    }
  },

  businesses: {
    1: {
      id: 1,
      name: "Tony's Tacos",
      address: "123 Fiesta Ln, Austin, TX",
      category: "Mexican",
      phone: "(555) 123-4567",
      website: "www.tonystacos.com",
      avg_rating: 4.5,
      photo_urls: ["/images/tacos.jpg", "/images/storefront.jpg"],
      review_ids: [1, 2]
    },
    2: {
      id: 2,
      name: "Beans & Brews Coffeehouse",
      address: "45 Main St, Denver, CO",
      category: "Coffee & Tea",
      phone: "(555) 987-6543",
      website: "",
      avg_rating: 3.8,
      photo_urls: [],
      review_ids: [3]
    }
  },

  reviews: {
    1: {
      id: 1,
      user_id: 1,
      business_id: 1,
      rating: 5,
      body: "Tacos were incredible. Must try the barbacoa!",
      created_at: "2025-07-08T12:30:00Z"
    },
    2: {
      id: 2,
      user_id: 2,
      business_id: 1,
      rating: 4,
      body: "Good food but a little pricey.",
      created_at: "2025-07-08T13:00:00Z"
    },
    3: {
      id: 3,
      user_id: 1,
      business_id: 2,
      rating: 3,
      body: "Nice atmosphere but the coffee was too bitter.",
      created_at: "2025-07-08T14:00:00Z"
    }
  },

  session: {
    user: {
      id: 1,
      username: "DemoUser"
    }
  },

  ui: {
    loading: false,
    modal: null, // e.g., 'login', 'signup', 'reviewForm'
    filter: {
      category: "All",
      location: "Austin, TX",
      rating: null
    }
  },

  errors: {
    session: [
      "Invalid email or password",
      "Account does not exist"
    ],
    reviews: [
      "Review body cannot be empty",
      "Rating must be between 1 and 5"
    ],
    businesses: [
      "Business name is required"
    ]
  }
}
