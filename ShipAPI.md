## **ShipAPI**
_I added a new API to computers placed on Ships to allow for greater access to Ship information! It will appear listed as both "ship" and as the Ship's name at the time of startup!_

### **Functions**

#### getWorldspacePosition
`getWorldspacePosition() -> table`

_This method grabs the central position of a Ship in worldspace!_
```lua
local pos = ship.getWorldspacePosition()
print("X: " .. pos.x)
print("Y: " .. pos.y)
print("Z: " .. pos.z)
```

***

#### getShipyardPosition
`getShipyardPosition() -> table`

_This method grabs the central position of a Ship in the Shipyard!_
```lua
local pos = ship.getShipyardPosition()
print("X: " .. pos.x)
print("Y: " .. pos.y)
print("Z: " .. pos.z)
```

***

#### getScale
`getScale() -> table`

_This method grabs the scale of a Ship!_
```lua
local scale = ship.getScale()
print("X Scale: " .. scale.x)
print("Y Scale: " .. scale.y)
print("Z Scale: " .. scale.z)
```

***

#### getQuaternion
`getQuaternion() -> table`

_This method grabs the rotation of a Ship as a Quaternion!_
*Note: This is meant to be used in conjuction with the [Quaternion API](https://github.com/TechTastic/CC-VS/wiki/Quaternion-API)!*
```lua
local rot = ship.getQuaternion()
print(quaternion.new(vector.new(rot.x, rot.y, rot.z), rot.w)
```

***

#### getVelocity
`getVelocity() -> table`

_This method grabs the linear velocity of a Ship!_
```lua
local vel = ship.getVelocity()
print("X Velocity: " .. vel.x)
print("Y Velcoity: " .. vel.y)
print("Z Velocity: " .. vel.z)
```

***

#### getMass
`geMass() -> number`

_This method grabs the mass of a Ship!_
```lua
local mass = ship.getMass()
print("Mass: " .. mass)
```

***

#### getId
`getId() -> number`

_This method grabs the ID of a Ship!_
```lua
local id = ship.getId()
print("Ship ID: " .. id)
```

***

#### getOmega
`getOmega() -> table`

_This method grabs the rotational velocity of a Ship!_
```lua
local omega = ship.getOmega()
print("X: " .. omega.x)
print("Y: " .. omega.y)
print("Z: " .. omega.z)
```

***

#### isStatic
`isStatic() -> boolean`

_This method tells whether a Ship is static!_
```lua
local response = "No"
if ship.isStatic() then
    response = "Yes"
end
print("Is This Ship Static? " .. response)
```

***

#### getMomentOfInertiaTensor
`getMomentOfInertiaTensor() -> table`

_This method grabs the moment of inertia tensor of a Ship as a 3x3 table!_
```lua
local tensor = ship.getMomentOfInertiaTensor()
print("Moment of Inertia Tensor")
for i=1,3,1 do
    print(textutils.serialize(tensor[i]))
end
```

***

#### getTransformationMatrix
`getTransformationMatrix() -> table`

_This method grabs the Ship to World Transformation Matrix as a 4x4 table!_
```lua
local matrix = ship.getTransformationMatrix()
print("Transform Matrix")
for i=1,4,1 do
    print(textutils.serialize(matrix[i]))
end
```

***

#### getSize
`getSize() -> table`

_This method grabs the size of a Ship!_
```lua
local size = ship.getSize()
print("X: " .. size.x)
print("Y: " .. size.y)
print("Z: " .. size.z)
```

***

#### getSlug
`getSlug() -> string`

_This method grabs the slug of a Ship!_
```lua
local slug = ship.getSlug()
print("Ship Name: " .. slug)
```

***

#### setSlug
`setSlug( string )`

_This method sets the slug of a Ship!_
```lua
local name = ...
ship.setSlug(name)
```

***

#### transformPositionToWorld
`transformPositionToWorld( vector ) -> table`
`transformPositionToWorld( number, number, number ) -> table`

_This method transforms the given position (vector or x, y, z) to the Worldspace position using the given Ship!_
```lua
local pos = vector.new(...)

local worldPos = ship.transformPositionToWorld(pos)
print("X: " .. worldPos.x)
print("Y: " .. worldPos.y)
print("Z: " .. worldPos.z)
```

***

#### getConstraints
`getConstraints() -> table`

_This method gets all current contraints for the given Ship as a list!_
```lua
local constraints = ship.getConstraints()
for id,con in pairs(constraints) do
    print("Constraint ID: " .. id)
    print("First Ship ID: " .. con.shipId0)
    print("Second Ship ID: " .. con.shipId1)
    print("Constraint Type: " .. con.type)
end
```