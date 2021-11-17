```js
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "peeped",
        email: "lfaksdjf@gmail.com",
        passwordDigest: "sdjfalksjdfhalsd",
        sessionToken: "fadfasd"
      }
    },
    products: {
      1: {
        id: 1,
        productName: "Apple Watch",
        description: " ",
        price: 5,
        quantity: 5,
        sellerId: 11
      }
    ...more
    },
    reviews: {
        1: {
           id: 1,
           productId: 1,
           score: 4,
           body: "this app is so good",
           userId: 2 
         }
    ...more
    },
    orders: {
        1: {
           id: 1, 
           productId: 1,
           cartId: 2
        }
    },
    carts: {
        1: {
           id: 1, 
           orderId: 1,
           userId: 2
        }
    },
    transactions: {
        1: {
           id: 1, 
           orderId: 1,
           userId: 2,
           status: "ordered"
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    productForm: ["Product title cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```