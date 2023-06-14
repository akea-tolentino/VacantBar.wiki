```js
{
  entities: {
    bars: {
      1: {
        id: 1,
        name: "Viridian",
        address: "2216 Broadway, Oakland, CA 94612",
        description: "Innovative cocktails & a menu of contemporary Asian-inspired food & desserts in a stylish locale.",
        type: "cocktail",
        price: 2,
        image_urls: []
      },
      2: {
        id: 2,
        name: "Dan Sung Sa",
        address: "2775 Telegraph Ave Oakland, CA 94612",
        description: "Late-night, wood-clad eatery offering Korean street fare such as corn cheese & spicy fried chicken.",
        type: "korean-eatery",
        price: 2,
        image_urls: []
      },
      3: {
        id: 3,
        name: "Hanshin Pocha",
        address: "4869 Telegraph Ave, Oakland, CA 94609",
        description: "Late-night, soju pub inspired by pocha, street vendors that originally served food out of covered wagons in Korea.",
        type: "korean-eatery",
        price: 2,
        image_urls: []
      },
       tags: {
        15: {
          id: 15,
          barId: 3,
          descriptor: "Good for Groups"
        },
      },
    reviews: {
        38: {
         id: 38,
         authorId: 111,
         barId: 1,
         rating: 5,
         body: "Viridian was wonderful! Excellent cocktails, inventive and flavorful food, this place has it all except for lots of space. Be prepared for a wait to get in."
      },
    },
    users: {
     111: {
        id: 111,
        email: "akea@email.com",
        fname: "Akea",
        lname: "Tolentino",       
      },
    },
    reservations: {
        1: {
           id: 1, 
           userId: 111,
           barId: 2,
           numGuests: 4,
           time: 19:00 
           seating_option: "bar",
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reservationForm: ["Reservation time/number of guests cannot be blank"],
  },
  session: { currentUserId: 111 }
}
```