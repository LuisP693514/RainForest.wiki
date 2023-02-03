```javascript

{
  entities:{
    users: {
      1: {
        id: 1,
        username: 'simbaInBrazil',
        email: 'youngSimba@madagascar.go'
      },
      2: {
        id: 2,
        username: 'koalaBear35',
        email: 'lazyb34r@trees.eat'
      },
      3: {
        id: 3,
        username: 'bigArrau22',
        email: 'turtle@forest.go'
      }
    },
    cart: {
      products: {
        4: {
          productId: 4
        },
        14: {
          productId: 14
        },
        productsList: [4, 14]
      }
    },
    reviews: {
      1: {
        id: 1,
        userId: 3,
        productId: 14,
        body: 'Loved the water, will buy again!!!',
        score: 5
      },
      2: {
        id: 2,
        userId: 1,
        productId: 4,
        body: 'Why would I ever need to buy a giant leaf? That price is ridiculous!',
        score: 1
      }
    }
  },
  errors: { 
    login: ['Invalid email and password combination']
  },
  session: { currentUserId: 3 }

}
```