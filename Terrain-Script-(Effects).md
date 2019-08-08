The `terrainScript` component is inline, meaning that is is written directly in the effect that uses it. For example:

```
effect MyEffect
	terrainScript terrainScripts12~!my_terrain_script -hardStop
end
```

**Keyword:** `terrainScript`

`terrainScript <resourceID> -loop -hardStop -hardStart -noStop`

### Options

`-loop`

`-noOverlap` or `-hardStop`

`-hardStart`

`-overlap` or `-noStop`
