## **ExtendedShipAPI**
_This API is an extension of ShipAPI specifically for Command Computers and has inherited the original methods! It will appear listed as both "ship" and as the Ship's name at the time of startup!_

### **Functions**

#### applyInvariantForce
`applyInvariantForce(xForce, yForce, zForce)`

_This method applies an invariant force to a Ship!_
```lua
local mass = ship.getMass()

ship.applyInvariantForce(0, 1000 * mass, 0)
```

***

#### applyInvariantForceAtPos
`applyInvariantForceAtPos(xForce, yForce, zForce, xPos, yPos, zPos)`

_This method applies an invariant force to a Ship at a position!_
```lua
local pos = ...
local mass = ship.getMass()

ship.applyInvariantForceAtPos(0, 1000 * mass, 0, pos.x, pos.y, pos.z)
```

***

#### applyInvariantTorque
`applyInvariantTorque(xTorque, yTorque, zTorque)`

_This method This method applies invariant torque to a Ship!_
```lua
local mass = ship.getMass()

ship.applyInvariantTorque(0, 1000 * mass, 0)
```

***

#### applyRotDependentForce
`applyRotDependentForce(xForce, yForce, zForce)`

_This method applies a rotation dependent force to a Ship!_
```lua
local mass = ship.getMass()

ship.applyRotDependentForce(0, 1000 * mass, 0)
```

***

#### applyRotDependentForceAtPos
`applyRotDependentForceAtPos(xForce, yForce, zForce, xPos, yPos, zPos)`

_This method applies a rotation dependent force to a Ship at a position!_
```lua
local pos = ...
local mass = ship.getMass()

ship.applyRotDependentForceAtPos(0, 1000 * mass, 0, pos.x, pos.y, pos.z)
```

***

#### applyRotDependentTorque
`applyRotDependentTorque(xTorque, yTorque, zTorque)`

_This method This method applies rotation dependent torque to a Ship!_
```lua
local mass = ship.getMass()

ship.applyRotDependentTorque(0, 1000 * mass, 0)
```

***

#### setStatic
`setStatic(boolean)`

_This method sets a Ship as static!_
```lua
ship.setStatic(true)
```