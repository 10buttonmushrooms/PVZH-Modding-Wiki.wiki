# General_Abilities
* * Gravestone (dont try it on plants game freezes)
```json
{
"$type":"PvZCards.Engine.Components.PlaysFaceDown, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{}
}
```
* * Teamup
```json
{
"$type":"PvZCards.Engine.Components.Teamup, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{ "Counters":
                 {
                  "IsPersistent":true,
                  "Counters":[ { SourceId:-1, Duration:0, Value:0 } ]
                 }
}
```
* * Aquatic
```json
{
"$type":"PvZCards.Engine.Components.Aquatic, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{ "Counters":
                 {
                  "IsPersistent":true,
                  "Counters":[ { SourceId:-1, Duration:0, Value:0 } ]
                 }
}
```
# Life abilities
* * Armor
```json
{
"$type":"PvZCards.Engine.Components.Armor, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{ 
             "ArmorAmount": {
             "BaseValue":0,
             }
}

//And add "Armor" to special abilities
special_abilities:["Armor"]
```
* * Unhurtable (Shieled)
```json
{
"$type": "PvZCards.Engine.Components.GrantAbilityEffectDescriptor, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data": {
     "GrantableAbilityType": "Unhurtable",
     "Duration": "Permanent",
     "AbilityValue": 0
              }
}
// Must be added via "GraantAbilityEffectDescriptor" in an "EffectEntitesDescriptor"
```
* * Untrickable
```json
{
"$type":"PvZCards.Engine.Components.Untrickable, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{ "Counters":
                 {
                  "IsPersistent":true,
                  "Counters":[ { SourceId:-1, Duration:0, Value:0 } ]
                 }
}

//And add "Untrickable" to special abilities
special_abilities:["Untrickable"]
```
# Attack stats
* * Deadly
```json
{
"$type":"PvZCards.Engine.Components.Deadly, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{ "Counters":
                 {
                  "IsPersistent":true,
                  "Counters":[ { SourceId:-1, Duration:0, Value:0 } ]
                 }
}

//And add "Deadly" to special abilities
special_abilities:["Deadly"]

```
* * Frenzy
```json
{
"$type":"PvZCards.Engine.Components.Frenzy, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{ "Counters":
                 {
                  "IsPersistent":true,
                  "Counters":[ { SourceId:-1, Duration:0, Value:0 } ]
                 }
}

//And add "Frenzy" to special abilities
special_abilities:["Frenzy"]
```
* * Truestrike (Bullseye)
```json
{
"$type":"PvZCards.Engine.Components.Truestrike, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{ "Counters":
                 {
                  "IsPersistent":true,
                  "Counters":[ { SourceId:-1, Duration:0, Value:0 } ]
                 }
}

//And add "Truestrike" to special abilities
special_abilities:["Truestrike"]
```
* * All lanes attack
```json
{
"$type":"PvZCards.Engine.Components.AttacksInAllLanes, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{}
}
```
* * Strikethrough
```json
{
"$type":"PvZCards.Engine.Components.Strikethrough, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{ "Counters":
                 {
                  "IsPersistent":true,
                  "Counters":[ { SourceId:-1, Duration:0, Value:0 } ]
                 }
}

//And add "Strikethrough" to special abilities
special_abilities:["Strikethrough"]
```
* * Splash damage
```json
{
"$type":"PvZCards.Engine.Components.SplashDamage, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{ "DamageAmount":1 }
}
```
* * Only Adjacent lanes attack (like rotobaga)
```json
{
"$type":"PvZCards.Engine.Components.AttacksOnlyInAdjacentLanes, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{}
}
```
* * Triple shot like threepeater
```json
{
"$type":"PvZCards.Engine.Components.Multishot, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{}
}
```

# Other
* * Place at front
```json
{
"$type":"PvZCards.Engine.Components.CreateInFront, EngineLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
     "$data":{}
}
```
