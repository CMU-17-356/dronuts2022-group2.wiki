# Specifications

Drone Object
```
{
  "id" : number, // Unique drone ID
  "charge" : number, // Remaining charge % [0,100]
}
```

User Object
```
{
  "username" : String, // Unique
  "password" : String, // Hashed password
  "full_name" : String,
  "previous_orders": [Doughnut] // List of donuts they've ordered
  "employee" : Boolean, // Boolean for whether user is an employee
}
```

Doughnut Object
```
{
  "name" : String, // Unique doughnut name
  "price" : number, // Float representation of price
  "description" : String, // Longer description of doughnut
}
```
Order Object
```
{
  "user" : User, // User
  "price" : number, // Float representation of price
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
    {
    "name" : "Chocolate",
    "price" : 1.99
    "description" : "A nice big chocolate doughnut."
    }: 2
    ,
  ]
}
```
Doughnut Object
```
{
  "name" : "Chocolate",
  "price" : 1.99
  "description" : "A nice big chocolate doughnut."
}
```
Order Object
```
{
  "user" : {
    "username" : "ricksanchez"
    "password" : "longrandomhash"
    "previous_orders": []
   }, // User
  "price" : 2.03, // Float representation of price
  "doughnuts" : [{
    "name" : "Chocolate",
    "price" : 1.99
    "description" : "A nice big chocolate doughnut."
   }], // List of ordered doughnuts
  "destination" : "4500 Centre Ave, Pittsburgh, PA 15213"
  "time" : Integer // Unix timestamp of order
}
```