Curse Slapper

``` 
#showtooltip 

/petattack 

/castsequence reset=target/combat,4 Corruption, Curse of Agony, Immolate,  Death Coil 

```

Soul Shard Be Gone

```

/run i="Soul Shard"d=GetItemCount(i)-5 for x=0,4 do for y=1,GetContainerNumSlots(x)do if(d>0)then l=GetContainerItemLink(x,y)if l and GetItemInfo(l)==i then PickupContainerItem(x,y)DeleteCursorItem()d=d-1 end end end end

```