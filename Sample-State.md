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
      user: {
        id: 3,
        username: 'bigArrau22',
        email: 'turtle@forest.go' 
      },
      products: {
        4: {
          id: 4,
          price: 40.54,
          description: 'It is a giant leaf',
          name: 'Big Tree Leaf'
        },
        14: {
          id: 14,
          price: 2.00,
          description: 'Nice clean river water',
          name: 'Amazon Spring'
        },
        productsList: [4, 14]
      }
    },
    reviews: {
      1: {
        id: 1,
        user_id: 3,
        product_id: 14,
        body: 'Loved the water, will buy again!!!',
        score: 5
      },
      2: {
        id: 2,
        user_id: 1,
        product_id: 4,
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