### Cast Renew IF Renew DOES NOT exist 
```
/run function b(k)for i=1,32 do if strfind(tostring(UnitBuff("target",i)),k)then return 1 end end end if not b("Renew") then CastSpellByName("Renew")end

```

### Smite FOE Heal Friend
```
#showtooltip  Smite
/run if UnitCanAttack("player","target") == 1 then CastSpellByName("Smite") else CastSpellByName("Heal") end

```

/cast [dead] Resurrection ; Heal

### Resurrect a DEAD target OR Heal a LIVING target
```
/cast [dead] Resurrection ; Heal

```