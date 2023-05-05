# jZoneLib documentation

# Color

## Constructor


```lua
(method) Color:Constructor(r: number, g: number, b: number, a: number)
```

## a


```lua
number
```

## b


```lua
number
```

## g


```lua
number
```

## r


```lua
number
```

## super


```lua
fun(class: string, ...any):BaseObject
```


---

# Color


```lua
BaseObject
```


---

# Color.Constructor


```lua
(method) Color:Constructor(r: number, g: number, b: number, a: number)
```


---

# Color.a


```lua
number
```


---

# Color.b


```lua
number
```


---

# Color.g


```lua
number
```


---

# Color.r


```lua
number
```


---

# ENV


```lua
table
```


---

# ENV.IS_SERVER


```lua
unknown
```


---

# ENV.lib_name


```lua
string
```


---

# ENV.name


```lua
unknown
```


---

# EventEmitter

## Constructor


```lua
(method) EventEmitter:Constructor()
```

## Register


```lua
(method) EventEmitter:Register(eventName: string, callback: fun(...vararg))
  -> table
```

## Trigger


```lua
(method) EventEmitter:Trigger(eventName: string, ...any)
```

## UnRegister


```lua
(method) EventEmitter:UnRegister(eventData: table)
```

## events


```lua
table
```

## super


```lua
fun(class: string, ...any):BaseObject
```


---

# EventEmitter


```lua
BaseObject
```


---

# EventEmitter.Constructor


```lua
(method) EventEmitter:Constructor()
```


---

# EventEmitter.Register


```lua
(method) EventEmitter:Register(eventName: string, callback: fun(...vararg))
  -> table
```


---

# EventEmitter.Trigger


```lua
(method) EventEmitter:Trigger(eventName: string, ...any)
```


---

# EventEmitter.UnRegister


```lua
(method) EventEmitter:UnRegister(eventData: table)
```


---

# EventEmitter.events


```lua
table
```


---

# Marker

## Constructor


```lua
(method) Marker:Constructor(id: number, eMarkerType: eMarkerType, position: vector3, direction: vector3, rotation: vector3, scale: Scale, color: Color, bobUpAndDown: boolean, faceCamera: boolean, rotate: boolean, textureDict: string, textureName: string, drawOnEnts: boolean)
```

## Draw


```lua
(method) Marker:Draw()
```

Draw the marker with the current settings

## SetBobUpAndDown


```lua
(method) Marker:SetBobUpAndDown(bobUpAndDown: boolean)
  -> Marker
```

## SetColor


```lua
(method) Marker:SetColor(color: Color)
  -> Marker
```

## SetDirection


```lua
(method) Marker:SetDirection(direction: vector3)
  -> Marker
```

## SetDrawOnEnts


```lua
(method) Marker:SetDrawOnEnts(drawOnEnts: boolean)
  -> Marker
```

## SetFaceCamera


```lua
(method) Marker:SetFaceCamera(faceCamera: boolean)
  -> Marker
```

## SetPosition


```lua
(method) Marker:SetPosition(position: vector3)
  -> Marker
```

## SetRotate


```lua
(method) Marker:SetRotate(rotate: boolean)
  -> Marker
```

## SetRotation


```lua
(method) Marker:SetRotation(rotation: vector3)
  -> Marker
```

## SetScale


```lua
(method) Marker:SetScale(scale: Scale)
  -> Marker
```

## SetTextureDict


```lua
(method) Marker:SetTextureDict(textureDict: string)
  -> Marker
```

## SetTextureName


```lua
(method) Marker:SetTextureName(textureName: string)
  -> Marker
```

## SetType


```lua
(method) Marker:SetType(eMarkerType: eMarkerType)
  -> Marker
```

## bobUpAndDown


```lua
boolean
```

## color


```lua
Color
```

## direction


```lua
vector3
```

## drawOnEnts


```lua
boolean
```

## faceCamera


```lua
boolean
```

## id


```lua
number
```

## p19


```lua
number
```

## position


```lua
vector3
```

## rotate


```lua
boolean
```

## rotation


```lua
vector3
```

## scale


```lua
Scale
```

## super


```lua
fun(class: string, ...any):BaseObject
```

## textureDict


```lua
string
```

## textureName


```lua
string
```

## type


```lua
eMarkerType
```


---

# Marker


```lua
BaseObject
```


---

# Marker.Constructor


```lua
(method) Marker:Constructor(id: number, eMarkerType: eMarkerType, position: vector3, direction: vector3, rotation: vector3, scale: Scale, color: Color, bobUpAndDown: boolean, faceCamera: boolean, rotate: boolean, textureDict: string, textureName: string, drawOnEnts: boolean)
```


---

# Marker.Draw

Draw the marker with the current settings


```lua
(method) Marker:Draw()
```


---

# Marker.SetBobUpAndDown


```lua
(method) Marker:SetBobUpAndDown(bobUpAndDown: boolean)
  -> Marker
```


---

# Marker.SetColor


```lua
(method) Marker:SetColor(color: Color)
  -> Marker
```


---

# Marker.SetDirection


```lua
(method) Marker:SetDirection(direction: vector3)
  -> Marker
```


---

# Marker.SetDrawOnEnts


```lua
(method) Marker:SetDrawOnEnts(drawOnEnts: boolean)
  -> Marker
```


---

# Marker.SetFaceCamera


```lua
(method) Marker:SetFaceCamera(faceCamera: boolean)
  -> Marker
```


---

# Marker.SetPosition


```lua
(method) Marker:SetPosition(position: vector3)
  -> Marker
```


---

# Marker.SetRotate


```lua
(method) Marker:SetRotate(rotate: boolean)
  -> Marker
```


---

# Marker.SetRotation


```lua
(method) Marker:SetRotation(rotation: vector3)
  -> Marker
```


---

# Marker.SetScale


```lua
(method) Marker:SetScale(scale: Scale)
  -> Marker
```


---

# Marker.SetTextureDict


```lua
(method) Marker:SetTextureDict(textureDict: string)
  -> Marker
```


---

# Marker.SetTextureName


```lua
(method) Marker:SetTextureName(textureName: string)
  -> Marker
```


---

# Marker.SetType


```lua
(method) Marker:SetType(eMarkerType: eMarkerType)
  -> Marker
```


---

# Marker.bobUpAndDown


```lua
boolean
```


```lua
boolean
```


---

# Marker.color


```lua
Color
```


```lua
Color
```


---

# Marker.direction


```lua
vector3
```


```lua
vector3
```


---

# Marker.drawOnEnts


```lua
boolean
```


```lua
boolean
```


---

# Marker.faceCamera


```lua
boolean
```


```lua
boolean
```


---

# Marker.id


```lua
number
```


---

# Marker.p19


```lua
integer
```


---

# Marker.position


```lua
vector3
```


```lua
vector3
```


---

# Marker.rotate


```lua
boolean
```


```lua
boolean
```


---

# Marker.rotation


```lua
vector3
```


```lua
vector3
```


---

# Marker.scale


```lua
Scale
```


```lua
Scale
```


---

# Marker.textureDict


```lua
string
```


```lua
string
```


---

# Marker.textureName


```lua
string
```


```lua
string
```


---

# Marker.type


```lua
eMarkerType
```


```lua
eMarkerType
```


---

# Radius


```lua
BaseObject
```


---

# Radius

## Constructor


```lua
(method) Radius:Constructor(id: any, position: any)
```

## IsIn


```lua
(method) Radius:IsIn()
  -> boolean
```

## OnEnter


```lua
(method) Radius:OnEnter(enter: fun(self: Radius))
  -> Radius
```

## OnLeave


```lua
(method) Radius:OnLeave(leave: fun(self: Radius))
  -> Radius
```

## SetAction


```lua
(method) Radius:SetAction(action: fun(self: Radius))
  -> Radius
```

## SetSize


```lua
(method) Radius:SetSize(size: number)
  -> Radius
```

## action


```lua
fun(self: Radius)
```

## entered


```lua
boolean
```

## events


```lua
EventEmitter
```

## id


```lua
number
```

## position


```lua
vector3
```

## size


```lua
number
```

## super


```lua
fun(class: string, ...any):BaseObject
```


---

# Radius.Constructor


```lua
(method) Radius:Constructor(id: any, position: any)
```


---

# Radius.IsIn


```lua
(method) Radius:IsIn()
  -> boolean
```


---

# Radius.OnEnter


```lua
(method) Radius:OnEnter(enter: fun(self: Radius))
  -> Radius
```


---

# Radius.OnLeave


```lua
(method) Radius:OnLeave(leave: fun(self: Radius))
  -> Radius
```


---

# Radius.SetAction


```lua
(method) Radius:SetAction(action: fun(self: Radius))
  -> Radius
```


---

# Radius.SetSize


```lua
(method) Radius:SetSize(size: number)
  -> Radius
```


---

# Radius.action


```lua
nil
```


```lua
fun(self: Radius)
```


---

# Radius.entered


```lua
boolean
```


---

# Radius.events


```lua
unknown
```


---

# Radius.id


```lua
any
```


---

# Radius.position


```lua
any
```


---

# Radius.size


```lua
integer
```


```lua
number
```


---

# STORED_ZONES


```lua
table
```


---

# Scale

## Constructor


```lua
(method) Scale:Constructor(x: number, y: number, z: number)
```

## super


```lua
fun(class: string, ...any):BaseObject
```

## x


```lua
number
```

## y


```lua
number
```

## z


```lua
number
```


---

# Scale


```lua
BaseObject
```


---

# Scale.Constructor


```lua
(method) Scale:Constructor(x: number, y: number, z: number)
```


---

# Scale.x


```lua
number
```


---

# Scale.y


```lua
number
```


---

# Scale.z


```lua
number
```


---

# Zone

## AddMarker


```lua
(method) Zone:AddMarker()
  -> Marker
```

## AddRadius


```lua
(method) Zone:AddRadius()
  -> Radius
```

## Constructor


```lua
(method) Zone:Constructor()
```

## GetMarker


```lua
(method) Zone:GetMarker(id: any)
  -> Marker
```

## Listen


```lua
(method) Zone:Listen()
```

## OnEnter


```lua
(method) Zone:OnEnter(enter: fun(self: Zone))
  -> Zone
```

## OnLeave


```lua
(method) Zone:OnLeave(leave: fun(self: Zone))
  -> Zone
```

## RemoveMarker


```lua
(method) Zone:RemoveMarker(marker: Marker)
  -> Zone
```

## SetAction


```lua
(method) Zone:SetAction(action: fun(self: Zone))
  -> Zone
```

## SetPosition


```lua
(method) Zone:SetPosition(position: vector3)
  -> Zone
```

## SetSize


```lua
(method) Zone:SetSize(size: number)
  -> Zone
```

## Start


```lua
(method) Zone:Start()
  -> Zone|nil
```

## Stop


```lua
(method) Zone:Stop()
  -> Zone|nil
```

## action


```lua
fun(self: Zone)
```

## context


```lua
string
```

## events


```lua
EventEmitter
```

## id


```lua
string
```

## markers


```lua
Marker[]
```

## position


```lua
vector3
```

## radius


```lua
Radius[]
```

## size


```lua
number
```

## started


```lua
boolean
```

## super


```lua
fun(class: string, ...any):BaseObject
```


---

# Zone


```lua
BaseObject
```


---

# Zone.AddMarker


```lua
(method) Zone:AddMarker()
  -> Marker
```


---

# Zone.AddRadius


```lua
(method) Zone:AddRadius()
  -> Radius
```


---

# Zone.Constructor


```lua
(method) Zone:Constructor()
```


---

# Zone.GetMarker


```lua
(method) Zone:GetMarker(id: any)
  -> Marker
```


---

# Zone.Listen


```lua
(method) Zone:Listen()
```


---

# Zone.OnEnter


```lua
(method) Zone:OnEnter(enter: fun(self: Zone))
  -> Zone
```


---

# Zone.OnLeave


```lua
(method) Zone:OnLeave(leave: fun(self: Zone))
  -> Zone
```


---

# Zone.RemoveMarker


```lua
(method) Zone:RemoveMarker(marker: Marker)
  -> Zone
```


---

# Zone.SetAction


```lua
(method) Zone:SetAction(action: fun(self: Zone))
  -> Zone
```


---

# Zone.SetPosition


```lua
(method) Zone:SetPosition(position: vector3)
  -> Zone
```


---

# Zone.SetSize


```lua
(method) Zone:SetSize(size: number)
  -> Zone
```


---

# Zone.Start


```lua
(method) Zone:Start()
  -> Zone|nil
```


---

# Zone.Stop


```lua
(method) Zone:Stop()
  -> Zone|nil
```


---

# Zone.action


```lua
nil
```


```lua
fun(self: Zone)
```


---

# Zone.context


```lua
unknown
```


---

# Zone.events


```lua
unknown
```


---

# Zone.id


```lua
string
```


---

# Zone.markers


```lua
Marker[]
```


---

# Zone.position


```lua
unknown
```


```lua
vector3
```


---

# Zone.radius


```lua
Radius[]
```


---

# Zone.size


```lua
integer
```


```lua
number
```


---

# Zone.started


```lua
boolean
```


```lua
boolean
```


```lua
boolean
```

---

# Enums


```lua
eEvents, eMarkerType
```

---

# jZoneLib


```lua
table
```


---

# jZoneLib.AddZone


```lua
function jZoneLib.AddZone(resourceName: string, zoneId: string, position: vector3, size: number)
```


---

# jZoneLib.Purge


```lua
function jZoneLib.Purge(resourceName: string)
```


---

# jZoneLib.StartZone


```lua
function jZoneLib.StartZone(resourceName: string, zoneId: string)
```


---

# jZoneLib.StopZone


```lua
function jZoneLib.StopZone(resourceName: string, zoneId: string)
```


---

# jZoneLib.UpdateZone


```lua
function jZoneLib.UpdateZone(resourceName: string, zoneId: string, position: vector3, size: number)
```

---

# require

```lua
function require(modname: string)
  -> any
```

---

# uuid


```lua
function uuid()
  -> string
```


---

# vector2

## x


```lua
number
```

## y


```lua
number
```


---

# vector3

## x


```lua
number
```

## y


```lua
number
```

## z


```lua
number
```


---

# vector4

## w


```lua
number
```

## x


```lua
number
```

## y


```lua
number
```

## z


```lua
number
```