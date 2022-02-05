# Specifications

Drone Object
```
{
  "id" : Integer, // Unique drone ID
  "charge" : Float, // Remaining charge % [0,100]
}
```

User Object
```
{
  "username" : String, // Unique
  "password" : String, // Hashed password
  "full_name" : String,
  "previous_orders": ?[[Doughnut]]
  "employee" : Boolean, // Boolean for whether user is an employee
}
```

Doughnut Object
```
{
  "name" : String, // Unique doughnut name
  "price" : Float, // Float representation of price
  "description" : String, // Longer description of doughnut
}
```
Order Object
```
{
  "user" : User, // User
  "price" : Float, // Float representation of price
  "doughnuts" : [Doughnut], // List of ordered doughnuts
  "destination" : String, // Longer description of doughnut
}
```

# Example Objects
Drone Object
```
{
  "id" : 2, 
  "charge" : 98, 
}
```

User Object
```
{
  "username" : "ricksanchez"
  "password" : "longrandomhash"
  "previous_orders": [
    [Order Object 1],
    [Order Object 2]
  ]
}
```

Donut Object
```
{
  "name" : "Chocolate",
  "price" : 1.99
  "description" : "A nice big chocolate donut."
}
```
Order Object
```
{
  "destination" : "4500 Centre Ave, Pittsburgh, PA 15213"

}
```