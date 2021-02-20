`Sample State`
```
{
  entities: {
    products: {
      123414124: {
        tcin: 123414124,
	title: 'Shoes',
        description: 'Genuine leather',
        price: '$20.00'
      }
      543211234: {
        tcin: 123414124,
	title: 'Shoes',
        description: 'Genuine leather',
        price: '$20.00',
      },
    },
    cart: {
      '123414124',
      '543211234',
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reject: ["Must include a comment"],
    story: ["Must include a title, description, and project id"]
  }
}`