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

If you have a tree like this set up and spawn an enemy (I usually use ancient soldiers or drifters), you should now be abl

---

### Think Nodes

---

