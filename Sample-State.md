```js
{
  entities: {
    events: {
      1: {
        id: 1,
        date: 2019-01-01
        eventName: "New Year's Party at App Academy",
        startTime: 13:00,
        endTime: 19:00,
        address: "123 Main Street",
        city: "San Francisco", 
        state: "CA", 
        zip: "12345",
        numTicketsAvailable: 100,
        description: "Join us at App Academy to celebrate the New Year!",
        imageUrl: "http://test.com/image.png",
        privateEventYN: true
      },
      2: {
        ...
      },
      3: {
        ...
      }
    },
    tickets: {
      840: { 
        id: 840, 
        orderNo: 20190101238458,
        purchaseDate: 2018-11-23,
        purchasePrice: 20.00, 
        confirmationCode: AJFLKAJSD
      }
    }
    users: {
      11: {
        id: 11,
        username: "eventgoer1029",
        firstName: "John", 
        lastName: "Doe",
        email: "fakeemail@gmail.com"
      },
      25: {
        ...
      }
    },
    currentEventCategories: {
       1: [6, 12] (eventId: categoryIds)
    },
    currentUserPurchases: {
       11: [7, 13, 63] (user_id: event_ids)
    },
    currentUserBookmarks: {
       11: [5,123,53] (user_id: event_ids)
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    eventForm: ["Description cannot be blank", "Invalid date"],
    purchaseForm: ["Sorry, only two tickets are left."]
  },
  session: { currentUserId: 11 }
}
```js