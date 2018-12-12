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
        ticket_type: "VIP",
        order_no: 20190101238458,
        purchase_date: 2018-11-23,
        purchase_price: 20.00, 
        confirmation_code: AJFLKAJSD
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
    currentUserPurchases: {
       11: [7, 142, 4123] (user_id: ticket_ids)
    },
    currentUserAttendedEvents: {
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