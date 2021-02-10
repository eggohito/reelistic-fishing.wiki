To add a custom entity, you'll have to edit the **`data\eggo.rf\loot_tables\custom.json`** and the **`data\eggo.rf\functions\list\custom.mcfunction`** files. But before that, you'll need to modify the **`data\eggo.rf\loot_tables\list.json`** file to include the **`custom.json`** loot table. It's omitted by default to avoid reeling nothing, since it's an empty loot table (by default).

## 

<ol>
<li>
<details>
<summary>The <b><code>list.json</code></b> loot table should look like this in order for everything to work:
(you can modify the value of <code>weight</code> to whatever value you prefer)</summary>

```json
{
    "type": "minecraft:generic",
    "pools": [
        {
            "rolls": 1,
            "entries": [
                {
                    "type": "minecraft:loot_table",
                    "name": "eggo.rf:fish",
                    "weight": 10
                }
            ]
        },
        {
            "rolls": 1,
            "entries": [
                {
                    "type": "minecraft:loot_table",
                    "name": "eggo.rf:custom",
                    "weight": 5
                }
            ]
        }
    ]
}
```

</details>
</li>

<li>
<details>
<summary>Afterwards, you need to add your own pool(s) into the <b><code>custom.json</code></b> loot table. This is needed for applying motion to the <code>/summon</code>ed entity later. This can also be used as a failsafe if things didn't go well in certain environments (in this case, Spigot/Paper). Here's an example: </summary>

```json
{
    "type": "minecraft:generic",
    "pools": [
        {
            "rolls": 1,
            "entries": [
                {
                    "type": "minecraft:item",
                    "name": "minecraft:prismarine_shard",
                    "weight": 60,
                    "functions": [
                        {
                            "function": "minecraft:set_nbt",
                            "tag": "{eggo: {rf: {custom: 1b, name: \"drowned\"}}}"
                        }
                    ]
                }
            ]
        }
    ]
}
```

</details>
</li>

<li>
<details>
<summary>You can then check the item if it has the tag <code>{eggo: {rf: {name: "drowned"}}}</code> in the <b><code>data\eggo.rf\functions\list\custom.mcfunction</code></b> file, like so: (we don't need to check for the <code>custom: 1b</code> tag, as the <b><code>data\eggo.rf\functions\tick.mcfunction</code></b> already does that)</summary>

```mcfunction
#> eggo.rf:list/custom
#
#   put your own elements here! MUST have an entry in the loot table for it to work!
#
# @within function eggo.rf:tick


# This is an example
execute if entity @s[nbt = {Item: {tag: {eggo: {rf: {name: "drowned"}}}}}] run summon drowned ~ ~1 ~ {Tags: ["eggo.rf.entity.motion_apply"]}
```

The scoreboard tag `eggo.rf.entity.motion_apply` is used for applying the motion of the reeled item to the tagged entity, but it's optional! Theoretically, you can run any commands you wish, but we'll stick with `summon` for now.
</details>
</li>

<li>
Finally, <code>/reload</code> should update the pack, and make it possible to reel in your added custom entities! I suggest temporarily adjusting the weights of the pools/tables to test it.
</li>
</ol>