```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "llemon@nbcuni.com",
        name: "Elizabeth Lemon"
      },
      2: {
        id: 2,
        email: "jdonaghy@nbcuni.com",
        name: "John Francis Donaghy"
      },
      3: {
        id: 3,
        email: "jmaroney@nbcuni.com",
        name: "Jenna Maroney"
      },
    },
    friends: {
      1: {
        id: 1,
        userId: 2,
        friendId: 1
      },
      2: {
        id: 2,
        userId: 1,
        friendId: 3
      },
    },
    bills: {
      1: {
        id: 1,
        creatorId: 1,
        description: "carp po boy with extra chuckle",
        note: null,
        payerId: 2,
        amount: 15.00
      },
      2: {
        id: 2,
        creatorId: 2,
        description: "decorative air holders",
        note: "for 100 episodes and an emmy...magazine cover story",
        payerId: 2,
        amount: 30.00
      }
    userBillShares: {
      1: {
        id: 1,
        billId: 1,
        userId: 1,
        amount: 7.50
      },
      2: {
        id: 2,
        billId: 1,
        userId: 2,
        amount: 7.50
      }
    },
    payments: {
      1: {
        id: 1,
        payerId: 1,
        receiverId: 2,
        amount: 1.00
      },
      2: {
        id: 2,
        payerId: 1,
        receiverId: 2,
        amount: 1.00
      }
    },
    comments: {
      1: {
        creatorId: 2,
        body: "these are pretty lame gifts, jack",
        billId: 2
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    users: [],
    session: [],
    friends: ["You are already friends"],
    bills: ["Total bill amount does not match share amount"],
    payments: []
  },
  session: { currentUserId: 1 },
  balanceAggregates: {
    owe: { 2: { user_id: 2, amount: 7.50 }},
    owed: {}
 }
}
```