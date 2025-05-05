This page is not currently complete because I don't know if I'm still debating if I want to keep this stuff.

```

    <EBSGFramework.SettingCategoryDef>
        <defName>EBSGExampleSettings</defName>
        <label>EBSG Framework example</label>
    </EBSGFramework.SettingCategoryDef>

    <EBSGFramework.SettingDef>
        <defName>EBSGBool</defName>
        <label>bool</label>
        <description>This is a bool setting.</description>
        <defaultToggle>True</defaultToggle>
        <type>Toggle</type>
        <category>EBSGExampleSettings</category>
    </EBSGFramework.SettingDef>

    <EBSGFramework.SettingDef>
        <defName>EBSGDropDown</defName>
        <label>dropdown</label>
        <type>Dropdown</type>
        <defaultValue>1</defaultValue>
        <dropLabels>
            <li>Zero</li>
            <li>One</li>
            <li>Two</li>
        </dropLabels>
        <category>EBSGExampleSettings</category>
    </EBSGFramework.SettingDef>

    <Operation Class="EBSGFramework.PatchOperationFlexibleSetting">
        <setting>EBSGBool</setting>
        <inactive Class="PatchOperationAdd">
            <xpath>Defs/EBSGFramework.SettingDef[defName="EBSGBool"]</xpath>
            <value>
                <positionInCategory>1</positionInCategory>
            </value>
        </inactive>
    </Operation>

    <Operation Class="EBSGFramework.PatchOperationFlexibleSetting">
        <setting>EBSGDropDown</setting>
        <operations>
            <li />
            <li Class="PatchOperationReplace">
                <xpath>Defs/EBSGFramework.SettingDef[defName="EBSGDropDown"]/label</xpath>
                <value>
                    <label>It is I, ME!</label>
                </value>
            </li>
        </operations>
    </Operation>

```