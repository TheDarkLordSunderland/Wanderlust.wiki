### Cast Renew IF Renew DOES NOT exist 
```
/run function b(k)for i=1,32 do if strfind(tostring(UnitBuff("target",i)),k)then return 1 end end end if not b("Renew") then CastSpellByName("Renew")end

```

--------

### Smite FOE Heal FRIEND
```
#showtooltip  Smite
/run if UnitCanAttack("player","target") == 1 then CastSpellByName("Smite") else CastSpellByName("Heal") end

```

--------

### Resurrect a DEAD target OR Heal a LIVING target
```
/cast [isplayer:target][dead] Resurrection ; Heal

```

-------
## Both of these macros must exist

### Roleplay Resurrection (1 / 2)
```
#showtooltip Resurrection
/cast [isplayer:target] {Roleplay}
/cast [isplayer:target] [dead] Resurrection

```

### Roleplay Resurrection (2 / 2)

```
/script if UnitIsDeadOrGhost("target") and  then SendChatMessage("RISE, Rat-Slapper %t.","YELL"); end
```