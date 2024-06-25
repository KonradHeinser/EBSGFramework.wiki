Think trees govern everything that a pawn may decide to do, from satisfying needs to punching things to using abilities. Normally, the last one is somewhat of a pain to handle with basic Rimworld stuff, so I set up this Thing Tree Stuff to hopefully streamline the process.

Most of this stuff will only help with setting up ability casting for both non-colonists and colonists, though a few of the things do have use outside of ability autocasting, the most important of which is the record passage ThinkNode.

WARNING : The EBSG think tree takes effect before the pawn satisfies needs, self tending, and most other things that a pawn will voluntarily do. This means that if you have something isn't designed for more emergency type situations, you should probably set up your own tree to handle it. This page will briefly discuss that topic later

---

### Record Passage

For those who aren't very familiar with think trees, this section won't make too much sense until later. This section can still be of help though as ThinkNode_RecordPassage is something designed to help with debugging issues. Its most basic appearance looks like this:

```
<li Class="EBSGFramework.ThinkNode_RecordPassage" />
```

This will create a log message every time a pawn reaches that point in the tree with the default text of "Point A has been passed - thinking pawn's name: " followed by the pawn's name. This is designed to make it easy to know who is even reaching this point in your tree, and will work even in trees outside of ones branching from the one in this framework. You can change the "Point A has been passed" portion of the message like so:

```
<li Class="EBSGFramework.ThinkNode_RecordPassage">
    <output>This is a new message</output>
</li>
```

That would change the message to be "This is a new message - thinking pawn's name: " followed by the pawn's name.

The node also has additional options that are disabled by default:
 - reportJob : Default (False) : Checks if the pawn has a current job def, and if it does it reports the defName it finds
 - reportStance : Default (False) : Checks the pawn's current stance (i.e. stance_busy), and if they currently have one it reports it. Has more use for those working on their own C# stuff
 - reportTarget : Default (False) : Reports the current target the pawn has. Unlike most times when this framework's think tree stuff checks for the current target, this won't do any sort of auto searching for a nearby enemy. It will only check for a currently targeted thing

---

### Handling Settings

While I doubt that this is something that you'd be thinking about this early in the process, this is important for those who want to use the EBSG Think Tree because one of the things it checks for is that there is any mod other than the framework registered in the EBSG Recorder. It does this so that if there is no other mod registered, it doesn't keep making the game process everything in the tree.

Settings added to the EBSG Recorder allow you to set points in your tree that completely disable everything after it if the setting is set to false. For example, EBSG_BasicThinkTree has one set up that will completely disable the entire tree (which can disable yours if you're using one of the insert tags) so people with performance issues or bugs can stop them:

```
    <ThinkTreeDef>
        <defName>EBSG_BasicThinkTree</defName>
        <insertTag>Humanlike_PostMentalState</insertTag>
        <insertPriority>100</insertPriority>
        <thinkRoot Class="ThinkNode_Priority">
            <subNodes>
                <li Class="EBSGFramework.ThinkNode_ConditionalEBSGSetting">
                    <uniqueID>EBSGFramework</uniqueID>
                    <settingID>EBSGThinkTree</settingID>
                    <subNodes>
                    </subNodes>
                </li>
            </subNodes>
        </thinkRoot>
    </ThinkTreeDef>
```

If you don't want settings, or just aren't sure yet, set up a patch operation like this so you can continue on. Think of the uniqueID as being similar to a defName, if someone else has the same one things may go downhill very fast:

```
    <Operation Class="PatchOperationAdd">
        <xpath>Defs/EBSGFramework.EBSGRecorder[defName="EBSG_Recorder"]/thinkTreeSettings</xpath>
        <value>
            <li>
                <uniqueID>InsertYourUniqueIDHere</uniqueID>
            </li>
        </value>
    </Operation>
```

If you already know some of the settings you want (i.e. a complete disable setting for just your stuff), you can expand upon the patch to include all the stuff you're looking to add. Two important notes. First, while the description is optional, the label is required. Without the label, errors will pop up whenever the mod menu is opened. Second, the setting you make will always default to being active unless you set defaultSetting to be false for the individual setting. The below code gives all the stuff you need to make settings. If you're looking to have more than two settings, just copy and paste another li under individualSettings:

```
    <Operation Class="PatchOperationAdd">
        <xpath>Defs/EBSGFramework.EBSGRecorder[defName="EBSG_Recorder"]/thinkTreeSettings</xpath>
        <value>
            <li>
                <uniqueID>InsertYourUniqueIDHere</uniqueID>
                <label>label</label>
                <description>optional description.</description>
                <individualSettings>
                    <li>
                        <settingID>settingA</settingID>
                        <label>label</label>
                        <description>optional description.</description>
                    </li>
                    <li>
                        <settingID>settingB</settingID>
                        <label>label</label>
                        <description>optional description.</description>
                        <defaultSetting>False</defaultSetting>
                    </li>
                </individualSettings>
            </li>
        </value>
    </Operation>
```

Sample think node:

```
                <li Class="EBSGFramework.ThinkNode_ConditionalEBSGSetting">
                    <uniqueID>InsertYourUniqueIDHere</uniqueID>
                    <settingID>settingA</settingID>
                    <subNodes>
                    </subNodes>
```

IMPORTANT NOTE : The EBSG Framework has two settings. The first is one sets the entire tree to be active or inactive, and the second is one that specifically enables/disables the colonist portion of the tree. While the tree is active by default, the colonist portion is inactive by default, so if you set up colonist auto-casting, you need to make a note for users that it will only be available if they enable it in the settings. Without activating it, only non-colonists will auto-cast. These settings only impact the EBSG_BasicThinkTree ThinkTreeDef and any tree that uses one of its insertTags

---

### Insert Tags

insertTags are something ThinkTreeDefs use to make it easier for other think trees to insert themselves in the middle of things. The EBSG Think Tree makes a bunch of these that check for various common conditions to minimize the chance that a bunch of mods will need to keep making these checks. As an important note, insertTags are not the only way that additional trees can be branch from an original one, they are just the method that EBSG_BasicThinkTree uses. Here's an example of how to use one to start a ThinkTreeDef:

```
    <ThinkTreeDef>
        <defName>NewDefName</defName>
        <insertTag>EBSGAI_NonColonist</insertTag>
        <insertPriority>100</insertPriority>
        <thinkRoot Class="ThinkNode_Priority">
            <subNodes>
                <li Class="EBSGFramework.ThinkNode_RecordPassage" />
            </subNodes>
        </thinkRoot>
    </ThinkTreeDef>
```

If you have a tree like this set up and spawn an enemy (I usually use ancient soldiers or drifters), you should now see the occasional message about that pawn passing point A. As the insertTag implies, this tree takes place for all non-colonists when the EBSG tree is reached. The vanilla humanlike tree has 4 insert tags:

 - Humanlike_PostMentalState : Happens before most voluntary actions, like satisfying needs, self tending, and drafted orders. The EBSG Think tree inserts here, but includes a check to ensure that drafted pawns don't have a current order
 - Humanlike_PostDuty : Happens after draft orders, npc self tending, and lord duty stuff, but before everything else
 - Humanlike_PreMain : Happens after prisoner stuff (i.e. escaping), emergency work, and eating
 - Humanlike_PostMain : Happens after pretty much everything. Most things from this point on are for idle pawns

As mentioned previously, the EBSG Think Tree is intended more for emergency stuff, like combat abilities. It's put before self tending to allow for healing abilities to be prioritized, and before general drafted stuff to allow for combat abilities to occasionally be used. In some cases, it may be better to use this more as a guide of making your own tree completely separate from the EBSG one. For example, if your ability is for something like [satisfying needs](https://github.com/KonradHeinser/EBSGFramework/wiki/Offset-Needs-Ability), it would be better to make a tree that uses the insertTag Humanlike_PreMain instead.

The EBSG_BasicThinkTree has 19 insertTags that can be used, which are encountered in the below order. Indentation indicates that if the previous condition failed, the specified tag will not be reached:
 - EBSGAI_Colonist : Just checks if the pawn is a colonist
   - EBSGAI_UndraftedAndFreeColonist : Checks if the pawn can "do a constant think tree job now"
     - EBSGAI_UndraftedColonist_NoEnemyOnMap : Checks that there aren't any active enemies in the map
     - EBSGAI_UndraftedColonist_ShotRecently : Checks if the pawn has been shot in the past 600 ticks
     - EBSGAI_UndraftedColonist_EnemyOnMap : Checks if there is an active enemy on the map
       - EBSGAI_UndraftedColonist_MeleeThreat : Checks if there is an enemy pawn within a range of 5
       - EBSGAI_UndraftedColonist_NearbyEnemy : Checks if there is any enemy pawn within a range of 40
       - EBSGAI_UndraftedColonist_ManyNearbyThreats : Checks if there are 5 enemy pawns within a range of 20
   - EBSGAI_DraftedAndFreePawn : Checks if the pawn is drafted and not doing something else
     - EBSGAI_DraftedColonist_ShotRecently : Checks if the pawn has been shot in the past 600 ticks
     - EBSGAI_DraftedColonist_EnemyOnMap : Checks if there is an active enemy on the map
       - EBSGAI_DraftedColonist_MeleeThreat : Checks if there is an enemy pawn within a range of 5
       - EBSGAI_DraftedColonist_NearbyEnemy : Checks if there is any enemy pawn within a range of 40
       - EBSGAI_DraftedColonist_ManyNearbyThreats : Checks if there are 5 enemy pawns within a range of 20
 - EBSGAI_NonColonist : Checks that the pawn is not a colonist
   - EBSGAI_NonColonist_ShotRecently : Checks if the pawn has been shot in the past 600 ticks
   - EBSGAI_NonColonist_MeleeThreat : Checks if there is an enemy pawn within a range of 5
   - EBSGAI_NonColonist_ManyNearbyThreats : Checks if there are 5 enemy pawns within a range of 20
   - EBSGAI_NonColonist_NearbyEnemy : Checks if there is any enemy pawn within a range of 40

---

### Think Node Conditionals

Think nodes are a topic so broad I wouldn't really be able to cover everything on this page if I wanted to, and even when I limit it to just conditionals, it's still too broad a category to talk about every one. Because of those issues, this section will actually be rather short because your best bet is to have a perusal through some vanilla think trees to find examples of some of them in use. I'm not planning on leaving you completely unprepared for this one though. 

First, up in [Handling Settings](https://github.com/KonradHeinser/EBSGFramework/wiki/Think-Tree-Stuff#handling-settings) we actually use two think nodes, ThinkNode_Priority and EBSGFramework.ThinkNode_ConditionalEBSGSetting. Most think nodes (though not all), have subNodes which can link to other think nodes (like more conditions) and the final job driver stuff (topic for later). Conditionals also have a few more tags within them beyond the subNodes tag. <invert>true</invert> is the one you will encounter the most because this is makes it so a conditional will only allow things to go through when it is NOT true. There are usually other tags available that depend on the conditional in question that sets up how it works, like the uniqueID and settingID tags from EBSGFramework.ThinkNode_ConditionalEBSGSetting.

Second, this is a list of some of the vanilla conditionals that may be useful. This list is far from extensive, but may help with setting up auto-casts. It has both the class and all of the specific tags for that conditional
 - ThinkNode_ConditionalHashIntervalTick : Sets how often it can be attempted. Allows you to stop the pawn from trying to cast the ability constantly when its not on cooldown
   - interval : Default (0) : How many ticks you want?
 - ThinkNode_ConditionalHasAbility : Checks to make sure the pawn has the ability you are trying to make them cast
   - ability : The AbilityDef in question. Must be filled out with an AbilityDef because there is no default
 - ThinkNode_ConditionalShotRecently : Checks if the pawn has been shot recently
   - thresholdTicks : Default (2500) : How recently the pawn was shot in ticks
 - ThinkNode_ConditionalHasHediff : Checks if the pawn has the hediff
   - hediff : The HediffDef in question. Must be filled out with a HediffDef because there is no default
   - severityRange : Default (0) : Range of minimum float values for severity. If not filled in, severity doesn't matter. If filled in, picks a random number in the range to see if the hediff severity is higher
 - ThinkNode_ConditionalAbilityCastLastTick : Ticks since the ability was last cast. Mostly useful for stopping the checks the subNodes do when the ability is on cooldown, or for stopping an ability with charges from expending all of them in quick succession
   - ability : The AbilityDef in question. Must be filled out with an AbilityDef because there is no default
   - minTicksAgo : Default (0) : Does as it promises. Usually set to the cooldown of the ability, but can be any integer
   - maxTicksAgo : Only really useful if the ability is intended to be used in quick succession with itself or another ability
 - ThinkNode_ConditionalNeedPercentageAbove : Checks the level of a specific need to make sure it is above the threshold. Only included in case the ability you're trying to set up changes need levels, be it with [this framework's comp](https://github.com/KonradHeinser/EBSGFramework/wiki/Offset-Needs-Ability) or through any other comp
   - need : The NeedDef to check for. Must be filled out with a NeedDef because there is no default
   - threshold : Default (0.0) : The minimum percentage as a decimal value (i.e. 10% becomes 0.1)
 - ThinkNode_ConditionalTotalDamage : Compares the total damage on all of the pawn's parts with the lethal damage threshold, and if higher than the threshold the condition is met
   - thresholdPercent : Default (0.25) : The percentage of the pawn's lethal damage threshold that they need to have taken to continue this branch. The float represents the percentage (i.e. 0.25 = 25%)

Keep in mind that the above list is not remotely close to being robust. It only contains conditionals that I have personally found useful for AI stuff, but you may find others that can help your particular case. Looking through various think trees that handle abilities may help you find some others, or if you're feeling particularly dangerous you can [decompile the vanilla code to try to find some other options](https://www.rimworldwiki.com/wiki/Modding_Tutorials/Decompiling_source_code)

And finally, this framework adds a few more conditionals that you can use that were missing from vanilla, or not as robust as I like. [You can find a full list here](https://github.com/KonradHeinser/EBSGFramework/wiki/EBSG-Specific-Think-Nodes).

---

### Job Givers

All the conditions are right, and now it's time for the final question. What do we do? Job Givers are even more varied than the think nodes, making it even more impossible to cover in any notable depth within this little guide. The short version, job givers in think trees are what tell the pawn to do something. They are added to the tree in subNodes similar to how a think node is added, but don't have subNodes themselves because they are the final product of what the introduction promises. "Think trees govern everything that a pawn may decide to do, from satisfying needs to punching things to using abilities".

The jobGivers I mention here only have one tag, ability, and this is because this guide isn't really intended to be a good example for anything beyond auto-casting abilities. Any of the jobGivers mentioned here that don't have "EBSGFramework." in front of them are vanilla jobGivers, and as such don't care if this framework is enabled:
 - JobGiver_AICastAbilityOnSelf : Cast the ability on the caster. This only works if the ability is either able to be applied on the caster through the targeting parameters, or has targetRequired set to false
 - JobGiver_AICastAnimalWarcall : Attempts to cast the ability on the nearest animal with no faction that doesn't have the BerserkWarcall MentalStateDef. The utility of this one is very limited, but listed here just in case someone finds a use for it
 - JobGiver_AIJumpEscapeEnemies : Targets a location as far away from hostiles as feasibly possible. Personally, I've only made this work with Verb_CastAbilityJump, but other ability verbs can likely work for this as well. As far as I know, escape abilities that rely on comps (like most teleportation abilities) generally will not work well for this, though there may be exceptions. Experimentation is your friend for this one
 - To Be continued


Partial example from one of the superhero genes. Blood Infusement is a hediff that applies benefits to the caster, and this portion of the think tree made the pawn automatically refresh the hediff with their ability (assuming they had it) whenever it dropped below a severity of 3.5 (normally checks for above, but invert causes it to check for below 3.5 severity)

```
                                    <li Class="ThinkNode_ConditionalHasAbility">
                                        <ability>SHG_Hemomancer_BloodInfusement</ability>
                                        <subNodes>
                                            <li Class="ThinkNode_ConditionalHasHediff">
                                                <hediff>SHG_Hemomancer_BloodInfusement</hediff>
                                                <severityRange>3.5</severityRange>
                                                <invert>true</invert>
                                                <subNodes>
                                                    <li Class="JobGiver_AICastAbilityOnSelf">
                                                        <ability>SHG_Hemomancer_BloodInfusement</ability>
                                                    </li>
                                                </subNodes>
                                            </li>
                                        </subNodes>
                                    </li>
```