{
  users: {
    1: {
      id: 1,
      username: "DemoUser",
      email: "demo@reviewhub.io",
      hashedPw: "$2a$10$abcdef...",
      businesses: {
        10: {
          id: 10,
          ownerId: 1,
          name: "Tony’s Tacos",
          address: "123 Fiesta Ln",
          city: "Austin",
          state: "TX",
          zipCode: "78701",
          priceRange: "$$",
          category: "Mexican",
          description: "Neighborhood taco joint with killer barbacoa."
        }
      },
      reviews: {
        1: {
          id: 1,
          userId: 1,
          businessId: 10,
          rating: 5,
          content: "Tacos were 🔥 — don’t skip the barbacoa!"
        },
        3: {
          id: 3,
          userId: 1,
          businessId: 11,
          rating: 3,
          content: "Nice vibe, but coffee was too bitter."
        }
      },
      images: {
        11: {
          id: 11,
          userId: 1,
          businessId: 10,
          url: "/images/tacos_front.jpg"
        },
        12: {
          id: 12,
          userId: 1,
          businessId: 10,
          url: "/images/tacos_closeup.jpg"
        }
      }
    },

    2: {
      id: 2,
      username: "JaneDoe",
      email: "jane@example.com",
      hashedPw: "$2a$10$xyz...",
      businesses: {},
      reviews: {
        2: {
          id: 2,
          userId: 2,
          businessId: 10,
          rating: 4,
          content: "Great food but a little pricey."
        }
      },
      images: {}
    }
  }
}
