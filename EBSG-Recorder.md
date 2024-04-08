This is a list of all the lists the EBSG recorder has. At the moment, there's only one item on the list, but in the future more may be added as I find or make more things that I want to make easy for modders to add to the EBSG record. Add this to your patches file, and replace the InsertListHere with whichever list you're looking to add too, and the InsertGeneDefNameHere with the defName of the gene you want to add to the list:

```
    <Operation Class="PatchOperationAdd">
        <xpath>Defs/EBSGFramework.EBSGRecorder[defName="EBSG_Recorder"]/InsertListHere</xpath>
        <value>
            <li>InsertGeneDefNameHere</li>
        </value>
    </Operation>
```

---

### The Lists

 - bloodfeederGenes : Cause the Rimworld's gene utility to flag pawns with any of the genes in this list as bloodfeeders