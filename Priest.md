### Cast Shadow Word: Pain IF Shadow Word: Pain DOES NOT exist 
```
/run local i,x=1,0 while UnitDebuff("target",i) do if UnitDebuff("target",i)=="Interface\\Icons\\Spell_Shadow_ShadowWordPain" then x=1 end i=i+1 end if x==0 then CastSpellByName("Shadow Word: Pain")end

```

--------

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
/cast [isplayer:target] [dead] {Roleplay}
/cast [isplayer:target] [dead] Resurrection

```

### Roleplay Resurrection (2 / 2)

```
/yell RISE, Rat-Slapper %t.
```