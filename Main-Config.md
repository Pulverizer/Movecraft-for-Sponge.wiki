| Setting | Default Value | Implemented |
|:------- |:-----:|:-----------:|
Locale | en | No
Debug | true | Yes
DisableSpillProtection | false | Yes
SinkCheckTicks | 100.0 | Yes - To Be Removed
TracerRateTicks | 5.0 | Yes
ManOverBoardTimeout | 30 | Partly - No /manoverboard
SilhouetteViewDistance | 200 | Supposedly
SilhouetteBlockCount | 20 | No
FireballLifespan | 6 | Yes
FireballPenetration | true | No
ProtectPilotedCrafts | true | Yes
AllowCrewSigns | true | Yes
SetHomeToCrewSign | true | No
RequireCreatePerm | false | Yes
TNTContactExplosives | true | No
FadeWrecksAfter | 0 | No
DisableShadowBlocks | | No
DurabilityOverride | | No
ReleaseOnCrewDeath | true | No

<br/><br/>
## Example Config:
```
Locale: en
Debug: true
DisableSpillProtection: false
SinkCheckTicks: 100.0
TracerRateTicks: 5.0
ManOverBoardTimeout: 30
SilhouetteViewDistance: 200
SilhouetteBlockCount: 20
FireballLifespan: 6
FireballPenetration: true
ProtectPilotedCrafts: true
AllowCrewSigns: true
SetHomeToCrewSign: true
RequireCreatePerm: false
TNTContactExplosives: true
FadeWrecksAfter: 0
DisableShadowBlocks:
    minecraft:double_stone_slab
DurabilityOverride:
    minecraft:double_stone_slab: 50
ReleaseOnCrewDeath: true
```