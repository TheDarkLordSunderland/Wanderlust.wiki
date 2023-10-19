### Print in chat all the positive buffs of your target
```
/run g=GameTooltip g:SetOwner(WorldFrame) t=GameTooltipTextLeft1 for i=1,32 do g:SetUnitBuff("target",i) if t:GetText() then DEFAULT_CHAT_FRAME:AddMessage(i.."="..t:GetText(),0.4,1,1) g:ClearLines() end end g:Hide()
```

### Wand Auto Target Nearest, No Toggle Off
```
#showtooltip Shoot
/run if (UnitName('target') == nil) then TargetNearestEnemy()end
/cast !Shoot

```