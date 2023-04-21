```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "michelle@gmail.com",
        firstName: "Michelle",
        lastName: "Chung",
        organizer: false
      },
    },
    events: {
      5: {
        id: 5,
        title: "Tech Conference 2023",
        description: "A technology conference focusing on AI",
        location: "San Francisco",
        dateTime: "2023-09-20T10:30:00",
        categoryId: 1,
        organizerId: 1,
        tags: "techology, conference, software"
      },
    },
    tickets: {
      1010: {
        id: 1010,
        eventId: 5,
        price: 30,
        userId: 1,
        orderNumber: 1001,
        orderDate: "2023-04-15",
        eventInformation: "Tech Conference 2023 - General Admission",
        quantity: 1
      },
    },
    likes: {
      100: {
        id: 100,
        eventId: 5,
        userId: 1
      },
    },
    categories: {
      1: {
        id: 1
      name: 'Technology'
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },

  errors: {

  },

  session: { currentUserId: 1 }
} 