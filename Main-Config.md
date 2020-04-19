| Setting | Default Value | Implemented |
|:------- |:-----:|:-----------:|
Locale | en | No
Debug   | true| Yes
DisableSpillProtection | false | ?
SinkCheckTicks | 100.0 | ?
TracerRateTicks | 5.0 | ?
ManOverBoardTimeout | 30 | No
SilhouetteViewDistance | 200 | ?
SilhouetteBlockCount | 20 | ?
FireballLifespan | 6 | ?
FireballPenetration | true | ?
ProtectPilotedCrafts | true | ?
AllowCrewSigns | true | ?
SetHomeToCrewSign | true | No
RequireCreatePerm | false | Yes
TNTContactExplosives | true | ?
FadeWrecksAfter | 0 | ?
DisableShadowBlocks | [] | No
DurabilityOverride | [] | No
SinkOnCrewDeath | true | ?
ReleaseOnCrewDeath | true | ?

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
SinkOnCrewDeath: true
ReleaseOnCrewDeath: true
```