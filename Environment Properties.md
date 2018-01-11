# Environment properties #

Jenkins now supports properties. Markers in files would be replaced with values from properties for each environment.

## Fantastic properties and where to find them... ##


```
#!bash
.
├── build
|   ├── env
|   |   | # Development properties -> SprintCI org
|   |   ├── dev.properties
|   |   | # Testing properties -> SprintTST2 org
|   |   ├── sit.properties
|   |   | # R10UAT -> R10UAT org
|   |   ├── r10uat.properties
|   |   | # UAT properties -> UAT org
|   |   ├── uat_new.properties
|   |   | # Support properties -> SuppTest org
|   |   ├── sup.properties
|   |   | # PROD properties -> PROD org
|   |   └── prod.properties
|   └── ...
└── src
    └── ...
```

## About ##
In properties file you can put your custom property which will replace marker in any deployable file. Property can be consist from multi level keys like in example below...

```
#!properties

<key>=<value>
<key>.<otherKey>=<value>
<key>.<otherKey>.<anotherKey>=<value>
```

As that Jenkins will replace any `$<value>` or `${<value>}` **which exists** in properties, I would suggest to be more specific (otherwise your value in, let's say Visualforce Page, will be replaced).

So, if you're replacing some value in **Labels**, then use `label.` as main key. Same for other replacements.

**!! Properties and it's keys are CASE-SENSITIVE !!**

Note: If properties file already has value used in a label. Re-use the label, avoid creating multiple labels for same value.
Also if ID is used as value then make sure its 18-digit.

## Examples ##

Properties file example:
```
#!properties

label.some_label=some value
```

### Metadata example ###

Assume we have metadata file as follows...

```
#!xml
<?xml version="1.0" encoding="UTF-8"?>
<CustomObject xmlns="http://soap.sforce.com/2006/04/metadata">
    <deploymentStatus>Deployed</deploymentStatus>
    <fields>
        <fullName>Mommy_Cat__c</fullName>
        <label>Mommy Cat</label>
        <referenceTo>Cat__c</referenceTo>
        <relationshipName>Cats</relationshipName>
        <type>Lookup</type>
    </fields>
    <label>Cat</label>
    <nameField>
        <label>Cat Name</label>
        <type>Text</type>
    </nameField>
    <pluralLabel>Cats</pluralLabel>
    <sharingModel>ReadWrite</sharingModel>
    <validationRules>
        <fullName>CatsRule</fullName>
        <active>true</active>
        <errorConditionFormula>Name = '${label_some_label}'</errorConditionFormula>
        <validationMessage>Name must be that of one of my cats</validationMessage>
    </validationRules>
</CustomObject>
```

This metadata file will be uploaded to SFDC

```
#!xml
<?xml version="1.0" encoding="UTF-8"?>
<CustomObject xmlns="http://soap.sforce.com/2006/04/metadata">
    <deploymentStatus>Deployed</deploymentStatus>
    <fields>
        <fullName>Mommy_Cat__c</fullName>
        <label>Mommy Cat</label>
        <referenceTo>Cat__c</referenceTo>
        <relationshipName>Cats</relationshipName>
        <type>Lookup</type>
    </fields>
    <label>Cat</label>
    <nameField>
        <label>Cat Name</label>
        <type>Text</type>
    </nameField>
    <pluralLabel>Cats</pluralLabel>
    <sharingModel>ReadWrite</sharingModel>
    <validationRules>
        <fullName>CatsRule</fullName>
        <active>true</active>
        <errorConditionFormula>Name = 'some label'</errorConditionFormula>
        <validationMessage>Name must be that of one of my cats</validationMessage>
    </validationRules>
</CustomObject>
```

### Apex example ###

Apex file in GIT

```
#!java

public class SomeClass {
    public someMethod(String someValue) {
        String concatValue = someValue + " - " + "${label_some_label}";
        System.debug(concatValue);
    }
}
```

Actual Apex file in SFDC

```
#!java

public class SomeClass {
    public someMethod(String someValue) {
        String concatValue = someValue + " - " + "some value";
        System.debug(concatValue);
    }
}
```

Firing `SomeClass.someMethod("test");` will result:

```
[DEBUG]:test - some value
```

## Eclipse plugins ##

Additionally, you can install plugin for Eclipse to help you write properties. Plugin name is **ResourceBundle Editor** (RBE for short) and can be found [HERE](http://essiembre.github.io/eclipse-rbe/).

After installation, you will have to select that you want to use RBE for editing properties. It can be done by right clicking on file > Open With... > ResourceBundle Editor

As shown on image below...

![rbe01.png](https://bitbucket.org/repo/8kkR97/images/3662682950-rbe01.png)}

Then instead of normal text view of file...

![rbe02.png](https://bitbucket.org/repo/8kkR97/images/1417415465-rbe02.png)

You'll get key tree structure for better navigation...

![rbe03.png](https://bitbucket.org/repo/8kkR97/images/1235747825-rbe03.png)