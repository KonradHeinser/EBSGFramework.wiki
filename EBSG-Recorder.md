The EBSG Recorder is a special def added by the framework that makes it easier for me to create lists of modded genes that are supposed to perform a specific function. For example, want to make a custom bloodfeeder gene? Normally that would require each mod makes a harmony patch on Rimworld's GeneUtility, but with one xml patch you can make the EBSG Framework handle that for you. Add this to your patches file, and replace the InsertListHere with whichever list you're looking to add to, and the InsertGeneDefNameHere with the defName of the gene you want to add to the list:

```
    <Operation Class="PatchOperationAdd">
        <xpath>Defs/EBSGFramework.EBSGRecorder[defName="EBSG_Recorder"]/InsertListHere</xpath>
        <value>
            <li>InsertGeneDefNameHere</li>
        </value>
    </Operation>
```

---

### The List : Maybe I'll add an s to that in the future

 - bloodfeederGenes : Cause the Rimworld's gene utility to flag pawns with any of the genes in this list as bloodfeeders