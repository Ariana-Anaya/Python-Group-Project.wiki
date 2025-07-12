{
  users: {
    /*
     * Keyed by user id.
     */
    1: {
      id: 1,
      username: "DemoUser",
      email: "demo@reviewhub.io",
      reviewIds: [1, 3],          // ⇐ user's reviews
      imageIds:  [11]             // ⇐ images the user uploaded
    },
    2: {
      id: 2,
      username: "JaneDoe",
      email: "jane@example.com",
      reviewIds: [2],
      imageIds:  []
    }
  },

  businesses: {
    /*
     * Businesses listed in the app.
     * ownerId references a user.
     */
    10: {
      id: 10,
      ownerId: 1,                       // ⇐ FK → users.id
      name: "Tony’s Tacos",
      address: "123 Fiesta Ln, Austin, TX",
      city: "Austin",
      state: "TX",
      zipCode: "78701",
      priceRange: "$$",
      category: "Mexican",
      phone: "(555) 123-4567",
      website: "https://tonystacos.com",
      avgRating: 4.5,
      description: "Neighborhood taco joint with killer barbacoa.",
      reviewIds: [1, 2],               // ⇐ reviews about this biz
      imageIds:  [11, 12]              // ⇐ photos for this biz
    },
    11: {
      id: 11,
      ownerId: 2,
      name: "Beans & Brews Coffeehouse",
      address: "45 Main St, Denver, CO",
      city: "Denver",
      state: "CO",
      zipCode: "80202",
      priceRange: "$",
      category: "Coffee & Tea",
      phone: "(555) 987-6543",
      website: "",
      avgRating: 3.8,
      description: "Chill vibe, single-origin espresso.",
      reviewIds: [3],
      imageIds:  []
    }
  },

  reviews: {
    /*
     * Each review belongs to a user & a business.
     */
    1: {
      id: 1,
      userId: 1,          // FK → users.id
      businessId: 10,     // FK → businesses.id
      rating: 5,
      body: "Tacos were 🔥 — don’t skip the barbacoa!",
      createdAt: "2025-07-08T13:00:22Z"
    },
    2: {
      id: 2,
      userId: 2,
      businessId: 10,
      rating: 4,
      body: "Great food but a little pricey.",
      createdAt: "2025-07-08T13:15:20Z"
    },
    3: {
      id: 3,
      userId: 1,
      businessId: 11,
      rating: 3,
      body: "Nice atmosphere, but coffee was too bitter.",
      createdAt: "2025-07-08T14:02:07Z"
    }
  },

  images: {
    /*
     * Images uploaded by users for businesses.
     * (Store CDN URLs; thumbnail URLs can be derived.)
     */
    11: {
      id: 11,
      userId: 1,          // FK → users.id
      businessId: 10,     // FK → businesses.id
      url: "/images/tacos_front.jpg"
    },
    12: {
      id: 12,
      userId: 1,
      businessId: 10,
      url: "/images/tacos_closeup.jpg"
    }
  },


  session: {
    user: { id: 1, username: "DemoUser" },  // null when logged-out
    token: "jwt-or-csrf-token-here"
  },


  ui: {
    loading: false,             // global spinner
    modal:   null,              // e.g., "login", "signup", "reviewForm"
    filters: {
      category: "All",
      location: "Austin, TX",
      rating:   null
    },
    reviewForm: {
      businessId: 10,
      rating: 5,
      body: ""
    }
  },


  errors: {
    session:   ["Invalid e-mail or password"],
    reviews:   ["Body cannot be empty", "Rating must be 1-5"],
    businesses:["Business name is required"]
  }
}
