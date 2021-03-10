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
        description: "No matter your goals, Atomic Habits offers a proven framework for improving--every day. James Clear, one of the 
        world's leading experts on habit formation, reveals practical strategies that will teach you exactly how to form good habits, 
        break bad ones, and master the tiny behaviors that lead to remarkable results.",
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
      }
    }

    authors: {
      1: {
        id: 1,
        name: "Benjamin Graham",
        biography: "Benjamin Graham (1894-1976), the father of value investing, has been an inspiration for many of today's most successful businesspeople. He is also the author of Securities Analysis and The Interpretation of Financial Statements.",
      },
      2: {
        id: 2,
        name: "James Clear",
        biography: "James Clear is an author and speaker focused on habits, decision-making, and continuous improvement. His work has 
                  appeared in the New York Times, Entrepreneur, Time, and on CBS This Morning. His website receives millions of visitors each month and hundreds of thousands subscribe to his popular email newsletter at jamesclear.com.",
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
        body: "I am sure this book is chalk full of good info! However it is certainly not a beginners book to investing. If you're like me and have no idea what the definition of terms like "net tangible assets", and "sub working capital" are it may be best to find a true beginners book as a prequel to this one. Lots of good info I cant yet understand.",
        rating: 4,
        author_id: 6,
        book_id: 1,
      },
      2: {
        id: 2,
        title: "A methodical way to achieve long-term behaviour change.",
        body: "I would highly recommend this book to anyone looking to improve and build good habits or stifle and destroy bad ones. As I have the audio version, one of the reasons I give the book 4/5 is due to the speed at which he speaks, which is not bad and I admit to being spoilt by the professional narrators of two other audiobooks in, Deep Work and Rejectionproof.",
        rating: 4,
        author_id: 6,
        book_id: 2,
      },
      3: {
        id: 3,
        title: "10/10 Great Book, Do Yourself the Favor of Buying the Paperback",
        body: "This is a great book for anyone who is interested in introducing themselves into the world of investing, or wants to hone their skills and better themselves. Although, while a great book I would not recommend it to anyone who doesn't have the discipline to treat this book as a college textbook. ",
        rating: 5,
        author_id: 8,
        book_id: 1,
      },
    }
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
}