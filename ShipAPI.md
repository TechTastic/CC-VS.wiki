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
```lua
local rot = ship.getQuaternion()

print("X: " .. rot.x)
print("Y: " .. rot.y)
print("Z: " .. rot.z)
print("W: " .. rot.w)
```

***

#### getRoll
`getRoll() -> number`

_This method grabs the roll of a Ship!_
```lua
local roll = ship.getRoll()

print("Roll: " .. roll)
```

***

#### getPitch
`getPitch() -> number`

_This method grabs the pitch of a Ship!_
```lua
local pitch = ship.getPitch()

print("Pitch: " .. pitch)
```

***

#### getYaw
`getYaw() -> number`

_This method grabs the yaw of a Ship!_
```lua
local yaw = ship.getYaw()

print("Yaw: " .. yaw)
```

***

#### getVelocity
`getVelocity() -> table`

_This method grabs the velocity of a Ship!_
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

_This method grabs the omega of a Ship!_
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

#### getRotationMatrix
`getRotationMatrix() -> table`

_This method grabs the Ship to World Rotation Matrix as a 4x4 table!_
```lua
local matrix = ship.getRotationMatrix()

print("Rotation Matrix")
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

#### getName
`getName() -> string`

_This method grabs the name of a Ship!_
```lua
local name = ship.getName()

print("Ship Name: " .. name)
```

***

#### setName
`setName(name)`

_This method sets the name of a Ship!_
```lua
local name = ...

ship.setName(name)
```