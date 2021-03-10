{
  entities: {
    books: {
      1: {
        id: 1,
        title: "The Intelligent Investor: The Definitive Book on Value Investing",
        description: ""This classic text is annotated to update Graham's timeless wisdom for today's market conditions.",
        category: "finance",
        Publication_date : February 21, 2006,
        author_id: 1
      },
      2: {
        id: 2,
        title: "Atomic Habits: An Easy & Proven Way to Build Good Habits & Break Bad One",
        description: "No matter your goals, Atomic Habits offers a proven framework for improving--every day.",
        category: "Psychology",
        Publication_date :October 16, 2018,
        author_id: 2,
      }
    },

    price: {
      1: {
        id: 1,
        book_id: 1,
        format_id: 1,
        price: 10.49,
      },
      2: {
        id: 2,
        book_id: 1,
        format_id: 2,
        price: 14.29,
      },
      3: {
        id: 3,
        book_id: 2,
        format_id: 1,
        price: 12.99,
      },
      4: {
        id: 4,
        book_id: 2,
        format_id: 3,
        price: 4.99,
      },
    }

    format: {
      1: {
        id: 1,
        description: kindle,
      },
      2: {
        id: 2,
        description: paperback,
      },
      3: {
        id: 3,
        description: audiobook,
      },
    }

    authors: {
      1: {
        id: 1,
        name: "Benjamin Graham",
        biography: "Benjamin Graham,the father of value investing, has been an inspiration for many of today's most successful businesspeople.",
      },
      2: {
        id: 2,
        name: "James Clear",
        biography: "James Clear is an author and speaker focused on habits, decision-making, and continuous improvement.",
      }
    },

    users: {
      11: {
        id: 6,
        username: "andy66",
        authoredReviewsIds: [1, 3],        
      },
      25: {
        id: 8,
        username: "lisa88",
        authoredReviewsIds: [2],
      }
    },
    reviews: {
      1: {
        id: 1,
        title: "Definitely not a beginners book!",
        body: "I am sure this book is chalk full of good info! However it is certainly not a beginners book to investing.",
        rating: 4,
        author_id: 6,
        book_id: 1,
      },
      2: {
        id: 2,
        title: "A methodical way to achieve long-term behaviour change.",
        body: "I would highly recommend this book to anyone looking to improve and build good habits or stifle and destroy bad ones.",
        rating: 4,
        author_id: 6,
        book_id: 2,
      },
      3: {
        id: 3,
        title: "10/10 Great Book, Do Yourself the Favor of Buying the Paperback",
        body: "This is a great book for anyone who is interested in introducing themselves into the world of investing.",
        rating: 5,
        author_id: 8,
        book_id: 1,
      },
    },
  
    ui: {
      loading: true/false
    },

    errors: {
      signIn:[password must be longer than 6 in length].
      signUp: ["Incorrect username/password combination"],
      reviewForm: ["Review body cannot be blank"],
    },

    session: { currentUserId: 6 },
  },
}