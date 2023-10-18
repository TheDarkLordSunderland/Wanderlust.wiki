### Wand Auto Target Nearest, No Toggle Off
```
#showtooltip Shoot
/run if (UnitName('target') == nil) then TargetNearestEnemy()end
/cast !Shoot

```