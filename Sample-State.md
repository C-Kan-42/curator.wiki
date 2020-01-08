```javascript {
  entities: {
    users: {
      1: {
        id: 1,
        name: "Prince",
        email: "purplerain@gmail.com",
        createdFeedIds: [2,3]   
      },
      2: {
        id: 2,
        name: "David Bowie",
        email: "fame@gmail.com",
        createdFeedIds: [1] 
      }
    },
    feeds: {
      1: {
        id: 1,
        title: "Travel",
        userId: 2,
        sourceIds: [1]
      },
      2: {
        id: 2,
        title: "Fashion",
        userId: 1,
        sourceIds: [2]
      },
      3: {
        id: 3,
        title: "Music",
        userId: 1,
        sourceIds: [3]
      }
    },
    sources: {
      1: {
        name: "NYT - Travel",
        url: "https://www.nytimes.com/section/travel",
        feedId: 1
      },
      2: {
        name: "Vogue",
        url: "https://www.vogue.com/",
        feedId: 2
      },
      3: {
        name: "Pitchfork",
        url: "https://pitchfork.com/",
        feedId: 3
      },
    },
   articles: {
       1: {
         title: "Crocs are out again - but were they ever 
         in?",
         author: "Anna Wintour",
         summary: "Crocs may be tolerated as water 
         shoes, or on dads. That's about it.",
         article_url: "https://www.vogue.com/article/venus-x-balenciaga-crocs-instagram-atlanta-platform-shoes-cam-kirk-studios",
         image_url: "https://assets.vogue.com/photos/5bc661b74ace522ddfde5f6c/master/w_1024%2Cc_limit/00-story-venus-x.jpg",
         sourceId: 2,
         currentUserRead: false
       },
       2: {
         title: "Listen to Prince’s Newly Unearthed “I Feel for You” Demo",
         author: "Noah Yoo",
         summary: "An early acoustic take on the song that was later famously covered by Chaka Khan",
         article_url: "https://pitchfork.com/news/listen-to-princes-newly-unearthed-i-feel-for-you-demo/",
         image_url: "https://media.pitchfork.com/photos/5da9f8064ee18500086a38ee/2:1/w_790/Prince.jpg",
         sourceId: 3,
         currentUserRead: true
       }
   },
   session: { 
        currentUser: {
           id: 1,
           name: "Prince"
        } 
   },
   errors: {
       session: ["Incorrect username/password combination"],
       feedForm: ["Feed title cannot be blank"],
   },
   ui: {
    loading: true/false
   }
} 

