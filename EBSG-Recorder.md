## Basic Additions

The EBSG Recorder is a special def added by the framework that makes it easier for me to create lists of modded genes that are supposed to perform a specific function. For example, want to make a custom bloodfeeder gene? Normally that would require each mod makes a harmony patch on Rimworld's GeneUtility, but with one xml patch you can make the EBSG Framework handle that for you. Add this to your patches file, and replace the InsertListHere with whichever list you're looking to add to, and the InsertRelatedDefNameHere with the defName of the thing you want to add to the list:

```
    <Operation Class="PatchOperationAdd">
        <xpath>Defs/EBSGFramework.EBSGRecorder[defName="EBSG_Recorder"]/InsertListHere</xpath>
        <value>
            <li>InsertRelatedDefNameHere</li>
        </value>
    </Operation>
```

---

### The List : Maybe I'll add an s to that in the future

 - bloodfeederGenes : Cause the Rimworld's gene utility to flag pawns with any of the genes in this list as bloodfeeders

---

## Linked Information

Sometimes the recorder requires multiple things that are linked together. When adding to these lists, rather than adding a single defName directly to the item, you will need to add a series of tags with related defNames within them so the Framework knows that they are related to each other. For The List of Items you replace InsertListHere with the first indented item, with each available tag being the items indented one extra time. There is an example of how to use this stuff at the bottom:

```
    <Operation Class="PatchOperationAdd">
        <xpath>Defs/EBSGFramework.EBSGRecorder[defName="EBSG_Recorder"]/InsertListHere</xpath>
        <value>
            <li>
                <tagA>InsertDefNameHere</tagA>
                <tagB>InsertOtherDefNameHere</tagB>
            </li>
        </value>
    </Operation>
```

---

### The List of Items : Maybe I'll get to add an s the list to make it harder to say and more confusing

- geneEvents : Connects genes to specific events that usually need a hard-coding to connect
   - gene : The gene to link
   - propagateEvent : The event that occurs on propagation. Only works with the vanilla ReimplantXenogerm ability comp and the vanilla Xenogerm thing class, along with any other comp/class that calls their PawnIdeo stuff

---

### Example for List of Items

If the bloodfeeder propagation event used this framework instead of hard coding, it would be added like this:

```
    <Operation Class="PatchOperationAdd">
        <xpath>Defs/EBSGFramework.EBSGRecorder[defName="EBSG_Recorder"]/geneEvents</xpath>
        <value>
            <li>
                <gene>Bloodfeeder</gene>
                <propagateEvent>PropagateBloodfeederGene</propagateEvent>
            </li>
        </value>
    </Operation>
```