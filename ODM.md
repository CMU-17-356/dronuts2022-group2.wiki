# Specifications

Drone Object
```
{
  "id" : Integer, // Unique drone ID
  "charge" : Integer, // Remaining charge % [0,100]
  "destination" : String, // Address of where drone is going
}
```

User Object
```
{
  "username" : String, // Unique
  "password" : String, // Hashed password
  "full_name" : String,
  "previous_orders": ?[[Donut]]
}
```

Donut Object
```
{
  "name" : String, // Unique donut name
  "price" : Number, // Float representation of price
  "description" : String, // Longer description of donut
}
```

# Example Objects
Drone Object
```
{
  "id" : 2, 
  "charge" : 98, 
  "destination" : "4500 Centre Ave, Pittsburgh, PA 15213"
}
```

User Object
```
{
  "username" : "ricksanchez"
  "password" : "longrandomhash"
  "full_name" : "Richard Sanchez"
  "previous_orders": [
    [Donut Object 1],
    [Donut Object 2]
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