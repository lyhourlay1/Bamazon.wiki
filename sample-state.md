```js
{
  entities: {
    products: {
      1: {
        id: 1,
        name: "Apple Watch",
        description,
        images: array,
        price,
        brand,
        userId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "peeped",       
      }
    },
    reviews: {
        1: {
           id: 1, 
           userId: 2,
           productId: 1
        }
    },
    cart: {
        1: {
           id: 1, 
           userId: 2,
           productId: 1
        }
    },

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