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
        description: "Join us at App Academy to celebrate the New Year!",
        image_url: "http://test.com/image.png",
        private_event_yn: true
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
        email: "fakeemail@gmail.com"
      },
      25: {
        ...
      }
    },
    currentUserPurchases: {
       11 (user_id): [7, 142, 4123] (ticket_ids)
    },
    currentUserAttendedEvents: {
       11 (user_id): [7, 13, 63] (event_ids)
    },
    currentUserBookmarks: {
       11 (user_id): [5,123,53] (event_ids)
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    eventForm: ["Description cannot be blank", Invalid date],
    purchaseForm: ["Sorry, only two tickets are left."]
  },
  session: { currentUserId: 25 }
}
```js