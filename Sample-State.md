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
        user_id: 2,
        friend_id: 1
      },
      2: {
        id: 2,
        user_id: 1,
        friend_id: 3
      },
    },
    bills: {
      1: {
        id: 1,
        creator_id: 1,
        description: "carp po boy with extra chuckle",
        note: null,
        payer_id: 2,
        amount: 15.00
      },
      2: {
        id: 2,
        creator_id: 2,
        description: "decorative air holders",
        note: "for 100 episodes and the emmy...magazine cover story",
        payer_id: 2,
        amount: 30.00
      }
    userBillShares: {
      1: {
        id: 1,
        bill_id: 1,
        user_id: 1,
        amount: 7.50
      },
      2: {
        id: 2,
        bill_id: 1,
        user_id: 2,
        amount: 7.50
      }
    },
    payments: {
      1: {},
      2: {},
      3: {}
    },
    comments: {
      1: {},
      2: {},
      3: {}
    },
  },
  ui: {
  },
  errors: {
  },
  session: {}
}
```