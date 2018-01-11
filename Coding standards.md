[TOC]

# Style
##	Indentation

All code should be correctly tabulated. Tabs are to be used as the unit of indentation and should be set to 4 spaces. Tabs should be used consistently in all source files in a project.
Tabs should be used to quickly identify blocks of code. Comments should be tabulated in line with the code blocks they refer to.

##	Spaces
A single space should be used to separate all operators (except increment / decrement), variables, literals, keywords, commas and semi-colons. Spaces should not be used after open parenthesis or before close parenthesis. 

```java
for (Integer © = 0, j = 0; © < 10; i++) {
   System.debug(© + 1);
} 
```

##	Braces
Opening braces should be used on the same line as their enclosing statement to make the code more compact and readable. Closing braces should be tabulated to align with the opening brace statement.
Nested braces should be aligned and indented for each level.

```java
for (Integer © = 0, j = 0; © < 10; i++) {
   for (Integer x = 0; x < 10; x++) {
      System.debug(© + 1);
   }
} 
```

##	Line Length
Avoid lines longer than 80 characters – these hamper readability and some terminal windows and tools do not handle these well.
Consider wrapping longer lines, and separating out each item for very long SOQL queries.

##	Wrapping Lines
When an expression will not fit on a single line, insert a line break according to these general principles:
	Break after a comma. 
	Break before an operator. 
	Prefer higher-level breaks to lower-level breaks. 
	Align the new line with the beginning of the expression at the same level on the previous line. 

Here is an example of breaking method calls: 

```java
someMethod(longExpression1, longExpression2, longExpression3, 
longExpression4, longExpression5);
```

Following are two examples of breaking an arithmetic expression. The first is preferred, since the break occurs outside the parenthesized expression, which is at a higher level.

```java
longName1 = longName2 * (longName3 + longName4 – longName5)
+ 4 * longname6; // PREFER

longName1 = longName2 * (longName3 + longName4
  - longName5) + 4 * longname6; // AVOID
```

Line wrapping for if statements should generally use the double tab rule, since conventional single tab indentation makes seeing the body difficult. For example:

```java
// DON’T USE THIS INDENTATION
if ((condition1 && condition2)
|| (condition3 && condition4)
    ||!(condition5 && condition6)) { // BAD WRAPS
    doSomethingAboutIt();            // MAKE THIS LINE EASY TO MISS
} 

// USE THIS INDENTATION INSTEAD
if ((condition1 && condition2)
    || (condition3 && condition4)
    || !(condition5 && condition6)) {
    doSomethingAboutIt ();
} 
// OR USE THIS
if ((condition1 && condition2) || (condition3 && condition4)
|| !(condition5 && condition6)) {
    doSomethingAboutIt ();
} 
```

##	camelCase notation
All names of functions in APEX classes and triggers and all variables should be named in camelBack, or lower camel case, notation. The first word is written with a lowercase initial, all subsequent words are written with an uppercase initial.

```java
For functions, the preferred format is <action><LogicalFunction> e.g.
createUserStoryPoints
For variables, the preferred format is <datatype><ValidName> e.g. 
listActiveAccounts 
intSeedQuantity 
strOpportunityName

Enforce lower camel case even when typing acronyms, e.g. 
parseXmlDbw 
loadHtmlFile
```

An exception to the camelBack notation is the declaration of constants in the code. Constants often need to be quickly identified, so the preferred naming convention is for the constant name to be in all uppercase, with underscores separating each word in the name, e.g.
MIN_WIDTH = 4;
In practice, there should be very limited use of final constants, as these should be handled in a separate table such as custom settings.

#	Commenting Style

APEX classes, triggers and Visualforce pages in all Syngenta force.com applications should have three types of comments :
	Modification Log
	In-line comments
	Method comments
See below for when and how to apply each commenting type.

##	Modification Log Comments
Modification logs should appear at the top of a class, page or trigger. The purpose of these comments is to give header information about the class, its business function and the list of developers who have worked on the code.
These comments help future developers see at a glance when the code was modified, and who can be contacted for clarification.

```java
/**************************************************************************************
Apex Class Name: CreateAppStatusOnOpprtunityStatus
Version 	: 1.0 
Created Date  	: 10 FEB 2015
Function 	: Trigger to Create Application_Status__c record on change of Opportunity 
  		  Status to Initiated Contact
Modification Log :
* Developer                   Date                   Description
* ----------------------------------------------------------------------------                 
* Shivkant Vadlamani         02/10/2015              Original Version
* Diego Cominazzini          02/13/2015              Added exception handling
*************************************************************************************/
```

##	Inline Comments (single-line and block)
Inline comments should be used sparingly and only when they add to the clarity of the code. When using method comments and modification log comments, developers may find in practice that inline comments are rarely used. As a general rule, code should be clear enough to understand without the need for over-commenting.
Short comments should appear in a single line, indented to the level of the code immediately following.

```java
public void insert (int element) {
	if (front == null) {
		//insert into an empty queue
		getDetails ();
	}
}
```
	

 If a comment cannot be written in a single line, it should follow the block line format:
	First line starts with a backslash and an asterisk
	Each additional line, including the final line, starts with *
	Final line ends with */

```java
if (iComparisonResult == Const.SETTINGS_CHANGED) {    
    /* Send broadcast message to all builders and clients to update       
    *  their drive mappings. */    
    this.sendBroadcastMessage(Message.CLIENT_ALL);
    this.sendBroadcastMessage(Message.BUILDER_ALL);
} 
```

##	Method Comments
Each method should be preceded  by a method comment – a special type of comment that gives the following information about the method it refers to:
	Method Name
	Description
	Return Type
	Parameters
Method comments should be written in the same format as inline block comments :

```java
/*
 * Method name	: getName
 * Description	: Returns a list on name in the database satisfying a certain condition
 * Return Type	: List<Contacts>
 * Parameter	: nil
 */

public List<Contacts> getName() {
    //code
}
```

#	Best Practices for APEX Class and Triggers
*the examples in this section contain triggers where functions are defined. We recommend defining all functions inside an APEX class, to be called in a trigger.

##	Ensure that code is Bulk-Safe
Ensuring that APEX code is bulk safe refers to the concept of making sure that the code can handle more than one record at a time. All of the records need to be processed as a bulk (e.g. avoiding DML operations inside a loop), in order to write scalable code and avoid hitting SFDC governor limits.
Example of poorly written code:

```java
trigger Account_Update on Account (before insert, before update) {
	// This only handles the first record in the Trigger.new collection
	// But if more than one Account initiated this trigger, those additional records 
// will not be processed
Account acc = Trigger.new[0];
List<Contact> contacts = [select id, salutation, firstname, lastname, email from contact where accountId = :acc.Id];
}
```

Only one Account record is handled because the code explicitly accesses only the first record in the Trigger.new collection by using the syntax Trigger.new [0]. Instead, the trigger should properly handle the entire collection of Accounts in the Trigger.new collection.

```java
	Trigger Account_Update on {Account (before insert, before update) {
List<String> accountNames = new List<String>();
// Loop through all records in the Trigger.new collection
	for (Account a: Trigger.new) {
		// concatenate the Name and billingState into the Description field
		a.Description = a.Name + ‘:’ + a.BillingState
}
}
```

The above code iterates across the entire Trigger.new collection with a for loop. Now if this trigger is invoked with a single Account or up to 200 Accounts, all records are properly processed. 
This principle also applies to test classes. Test classes should run on a batch of 200 records in order to make sure that the code is bulk-safe.

##	Avoid SOQL Queries and DML Operations inside a Loop
There is a governor limit that enforces a maximum number of SOQL queries.  When queries are placed inside a for loop, a query is executed on each iteration and the governor limit is easily reached.  Instead, move the SOQL query outside of the for loop and retrieve all the necessary data in a single query. Example of poorly written code:

```java
trigger Account_UpdateContacts Account (before insert, before update) {
	//For loop to iterate through all the incoming Account records
	for (Account a : Trigger.new) {
		/* THIS FOLLOWING QUERY IS INEFFICIENT AND DOESNN’T SCALE
Since the SOQL Query for related Contacts is within the FOR loop, if this trigger is executed with more than 100 records, the trigger will exceed the trigger governor limit of maximum 100 SOQL Queries issued.
*/
List<Contact> contacts = [select id, salutation, firstname, lastname, email from Contact where accountId =: a.Id];
for (Contact c: contacts) {
System.debug(‘Contact Id[‘ + c.Id + ‘], FirstName]’ + c.firstname + ‘], LastName[‘ + c.lastname + ‘]’ );
c.Description = c.salutation + ‘ ‘ + c.firstname + ‘ ‘ + c.lastname;
/* 
  THIS FOLLOWING DML STATEMENT IS INEFFICIENT AND DOESN’T SCALE
  Since the UPDATE dml operation is within the FOR loop, if this   
  trigger with more than 150  records, the trigger will exceed the    
  trigger governor of maximum 150 DML Operations
*/
update c;
}
		}
}
```

Should be written as:

```java
trigger Account_UpdateContacts on Account (before insert, before update) {
//This queries all Contacts related to the incoming Account records in a single SOQL
	//This is also an example of how to use child relationships in SOQL
List<Account> accountsWithContacts = [select id, name, (select id, salutation, description, firstname, last name, email from Id =: accountId;
	List<Contact> contactsToUpdate = new List<Contact>{};
	//For loop to iterate through all the queries Account records
	for (Account a: accountsWithContacts) {
		//Use the child relationships dot syntax to access the related Contacts
		for (Contact c: a.Contacts) {
System.debug(‘Contact Id[‘ + c.Id +  ‘], FirstName[‘ + c.firstname + ‘], LastName);
c.Description = c.salutation + ‘ ‘ + c.firstname + ‘ ‘ + c.lastname;
			contactsToUpdate.add©;
}
	}
	//Now outside the FOR loop, perform a single Update DML statement.
	Update contactsToUpdate;
	}
```

##	Use Collections and Streamlined Queries in a Loop
It is important to use Apex Collections to efficiently query data and store the data in memory.  A combination of using collections and streamlining SOQL queries can substantially help writing efficient Apex code and avoid governor limits 

```java
trigger Account_UpdateOpptys on Account (before delete, before insert, before update) {
//This code inefficiently queries the Opportunity object in two separate queries
List<Opportunity> opptysClosedLost = [select id, name, closeddate, stagename from Opportunity where accounted in :Trigger.newMap.keySet() and StageName = ’Closed – Lost’];
List<Opportunity> opptysClosedWon = [select id, name, closeddate, stagename
from Opportunity where accounted in :Trigger.newMap.keySet() and StageName=’Closed – Won’];
for (Account a : Trigger.new) {
//This code inefficiently has two inner FOR loops
	//Redundantly processes the List of Opportunity Lost
	for (Opportunity o: opptysClosedLost) {
		If (o.accountid == a.id)
			System.debug(‘Do more logic here…’);
   	}

	for (Opportunity o: opptysClosedWon){
		If (o.accountid == a.id)
			System.debug(‘Do more logic here…’);
   	}
}
	}
```

Unnecessary querying of the opportunity records in two separate queries.  Use of two inner for loops that redundantly loop through the list of opportunity records just trying to find the ones related to a specific account.  Instead, the code should be written as:

```java
List<Account> accountsWithOpptys = [select id, name, (select id, name, closeddate, 
stagename from Opportunity where accountId IN : Trigger.newMap.keySet() and (StageName = ’Closed – Lost’ OR StageName = ’Closed – Won’ )) from Account where Id IN   Trigger.newMap.keySet()];

for (Account a : Trigger.new) {
	for (Opportunity o: a.Opportunities) {
		If (o.StageName == ‘Closed – Won’)
			System.debug(‘Do more logic here…’);
}
	
for (Opportunity o: opptysClosedWon) {
		If (o.StageName == ‘Closed – Lost’)
			System.debug(‘Do more logic here…’);
   	}
}
```

##	Only Create a Single Trigger per Object
It is important to avoid redundancies and inefficiencies when deploying multiple triggers on the same object. If developed independently, it is possible to have redundant queries that query the same dataset or possibly have redundant for statements. Each trigger that is invoked does not get its own governor limits. Instead, the first trigger defines the entry point and therefore defines the context of the governor limit calculations. So instead of only the one trigger getting a maximum of 20 queries, all triggers on that same object will share those 20 queries. 
Any logic that needs to be performed should be called via classes through the single trigger.  This will make the lifecycle of the record update predictable and controlled.

For example, if we are writing a trigger on account object on following events:
beforeInsert
afterInsert
beforeUpdate
afterUpdate

We should create the trigger as below:

```java
trigger AccountTrigger on Account (before insert, before update, after insert, after update) {
		// Checks if this is before event
If (Trigger.isBefore) {
	// Event is before Insert
	If (Trigger.isInsert) {
		// do something
	}
	
// Event is before update
If (Trigger.isUpdate) {
	// do something
}
}

// Checks if this is after event
If (Trigger.isAfter) {
	// Event is before Insert
	If (Trigger.isInsert) {
		// do something
	}
	

// Event is before update
If (Trigger.isUpdate) {
	// do something
}
}
	}
```

The business logic should be written in apex class and called from trigger instead of writing the business logic in trigger.  For example:

```java
trigger AccountTrigger on Account (before insert, before update) {
// Checks if this is before event
If (Trigger.isBefore) {
	// Event is Insert
	If (Trigger.isInsert) {
		AccountClass.createAccount();
	}
	
// Event is Update
If (Trigger.isUpdate) {
	AccountClass.updateAccount();
}
}
	}
```

## Trigger Framework
Use the Trigger framework implemented based on the SYT_TriggerFactory.
A typical trigger will look as below for the object Tank__c:

```java
trigger TRG_Tank on Tank__c (after update) {
   	/*  The following code disables the trigger execution if there is an entry in the 
   	*  Disable Triggers custom setting for the active user or profile. 
   	*/ 
    	Disable_Triggers__c dt = Disable_Triggers__c.getInstance(UserInfo.getUserId());
if(dt!=null && dt.Objects__c!=null && (dt.Objects__c.contains('Tank__c') && dt.Triggers__c)){
        	System.debug('TankTrigger disabled.');
    		return;
    	}
    	SYT_TriggerFactory.createTriggerDispatcher(Tank__c.sObjectType);
}
```

As shown above, all Triggers should include the Disable Trigger framework. It should call the disable trigger custom setting to make sure that in case the trigger should not run for the logged in user the logic is skipped.
The framework calls the dispatcher class for the object. The class name will follow the nomenclature, <object name without ‘__c’ and special characters including ‘_’>TriggerDispatcher’ 
In this case it is called ‘TankTriggerDispatcher’. The after update context will be called in this class as such:




```java

/**
* @author bl@deloitte.com
* @date 09/21/2016
* @description This class extends the SYT_TriggerDispatcherBase to provide the dispatching functionality for the trigger actions 
*        on the Tank object. The event handlers support allowing and preventing actions for reentrant scenarios. 
*        This is controlled by the flag isBeforeXxxxx and isAfterXxxxx member variables. These variables need to be set
*        to true before invoking the handlers and set to false after the invocation of the handlers. Resetting is MUST
*        as otherwise unit tests MAY fail. The actual actions should be placed in the handlers (in a separate class).
*/
public class TankTriggerDispatcher extends SYT_TriggerDispatcherBase {
/** 
  * @author bl@deloitte.com
  * @date 09/21/2016
  * @description Called by the trigger framework to carry out the actions after the records are updated. If there is an
  *        existing call running on the same context, the rentrant call will utilize the handler that was created
  *        in the original call.
  * @param SYT_TriggerParameters Contains the trigger parameters which includes the record(s) that got updated.
  */  
  public virtual override void afterUpdate(SYT_TriggerParameters tp) {
    if(!isAfterUpdateProcessing) {
      isAfterUpdateProcessing = true;
      execute(new TankAfterUpdateTriggerHandler(), tp, SYT_TriggerParameters.TriggerEvent.afterUpdate);
      isAfterUpdateProcessing = false;
    }
    else execute(null, tp, SYT_TriggerParameters.TriggerEvent.afterUpdate);
  }
}
```

As shown above the logic calls another class specific for this object. Make sure to create this class, which will call code snippet for a specific trigger context for the object. In this case the object is ‘Tank__c’ and the context will be ‘after update’. The nomenclature for this class should follow 
<object name without ‘__c’ and special characters including ‘_’><Trigger context without spaces>’TriggerHandler’.
In this the case the name will be ‘TankAfterUpdate’.

The trigger context class will look like as below –

```java
/**************************************************************************************
* Apex Class Name    :     TankAfterUpdateTriggerHandler
* Version            :     1.0
* Created Date       :     21/Sep/2016
* Function           :     This is a handler class for tank trigger
* Modification Log
* Developer                   Date                   Description
* ----------------------------------------------------------------------------
* Badri Narayan            09/21/2016                Created.
*************************************************************************************/
public class TankAfterUpdateTriggerHandler extends SYT_TriggerHandlerBase {
    /********************************************************************************************
    * Method   : mainEntry
    * Description: mainEntry method with all the values
    * ------------------------------------------------------------------------------------------
    * Date          Name                    Modification Description
    * ------------------------------------------------------------------------------------------
    * 21-Sep-2016  Badri Narayan            Created     
    ********************************************************************************************/
  public override void mainEntry(SYT_TriggerParameters tp) {
    TankHelper.updateEPIestablishedonAcc((List<Tank__c>)tp.newList, (Map<Id, Tank__c>)tp.oldMap, true);
    
  }
  
  public override void updateObjects() {
    // for demonstration purposes, don't do anything here...
  }
}
```

The main logic for the trigger should be included in a Helper class as called above. The nomenclature for this class will follow <object name without ‘__c’ and special characters including ‘_’>’Helper’.
In this case it is ‘TankHelper’.

This framework will govern any trigger created for a new object.


## Querying Large Data Sets
SOQL queries that return multiple records can only be used if the query results do not exceed 50,000 records. If the query results return more than 50,000 records, then a SOQL query for loop must be used instead

```java
// A runtime exception is thrown if this query returns 50,001 or more records.
Account[] accts = [SELECT Id FROM Account];
for (List<Account> accts : [Select id, name FROM Account WHERE Name LIKE ‘Acme’])
{
//Your code here
}
```

##	Do Not Hardcode – Especially IDs
When deploying Apex code between sandbox and production environments, or installing Force.com AppExchange packages, it is essential to avoid hard coding IDs in the Apex code.  If the record IDs change between environments, the logic can dynamically identify the proper data to operate against and not fail.  Example of hard coding IDs:

```java
for (Account a:Trigger.new) {
//Error – hardcoded the recordtype id 
If (a.RecordTupeId == ’032310232213War’) {
//do some logic here
} else if (a.RecordTypeId==’0123434433454Km’) {
//do some logic …
}
}
```

The following example queries for the record types in the code, stores the dataset in a map collection for easy retrieval, and ultimately avoids any hard coding. By ensuring no IDs are stored in the Apex code, you are making the code much more dynamic and flexible – and ensuring that it can be deployed safely to different environments. 

```java
List<RecordType> rtypes = [Select Name, Id From RecordType 
			     where sObjectType = ’Account’ and isActive=true];
//Create a map between the Record Type Name and Id for east retrieval
Map<String,String> accountRecordTypes = new Map<String,String>();

for (RecordType rt: rtypes) {
	accountRecordTypes.put(rt.Name, rt.Id);
for (Account a: Trigger.new) {
	//Use the Map collection to dynamically retrieve the Record Type Id
	//Avoid hardcoding Ids in the Apex code
	If (a.RecordTypeId == accountRecordTypes.get(‘Healthcare’)) {
		//do some logic here
	} else if (a.RecordTypeId == accountRecprdTypes.get(‘High Tech’)) {
		//do some logic here for a different record type…
	}
}
```

##	Prevent SOQL Injections by Escaping
If dynamic SOQL is used, the SOQL should be escaped using String.escapeSingleQuotes() method.  For example:

```java
String strTaskQueryAll = ‘select id, ownerid, subject, status, description, activitydate,
whatid, whoid, Campaign_Member_Status__c from Task where isclosed = false ‘ +
filterAssign + filterStatus + filterSubject + filterCamMemStatus + ‘ and
CampaignID__c = \’’ + string.escapeSingleQuotes(strCampaignID) + ‘\’ limit 400’;

Database.Query(strTaskQueryAll);
```

##	Exception Handling
Try catch and finally methods should be used in all Apex classes and trigger to catch exceptions when executing apex code.
The correct exception handling framework should be used. Examples are given below:

```java
Trigger OpportunityLineItem_CreateAsset on OpportunityLineItem (after insert) {
try {
		//Do something
	}
	catch (Exception ex) {
		//Log the error in custom object
Exception_Log__c exceptionLogRecord = ExceptionLogHelperClass.createExceptionLogRecord(
‘Opportunity’, 
null,
‘OpportunityLineItem_CreateAsset’,
‘After Insert’ ,
‘Technical Exception’,
UserInfo.getUserId(),  
Ex.getStackTraceString(),
Ex.getMessage());
            
insert exceptionLogRecord;	
}
}
```

For Integrations, the overloaded method in ExceptionLogHelperClass.createExceptionLogRecord can be used.
A try-catch should only be put in place if an error is expected to occur. Any unexpected errors, should be shown on the page.
i.	For page controllers, an error message should be shown on the VF page.
ii.	For triggers, the error message should show on the layout.
iii.	Exception log object should always be used.


##	Constant Declaration
In no case should literals (especially string literals) be used in code logic.  For example, the following code:


```java
If (to.Active__c == ‘Waiting Removal’)   
assignmentStatus  = to.Territory__r.Name;
else if (to.Active__c == ‘Removed’)   
assignmentStatus  = to.Territory__r.Name;
```

Should be rewritten as:

```java
If (to.Active__c == TerritoryOutletAssignmentStatus.WAITING_REMOVAL)   
assignmentStatus  = to.Territory__r.Name;
else if (to.Active__c == TerritoryOutletAssignmentStatus.REMOVED)   
assignmentStatus  = to.Territory__r.Name;
```

With the supporting constant declaration style:

```java
public class TerritoryOutletAssignmentStatus {
public static final string WAITING_REMOVAL = ‘Waiting Removal’;
public static final string REMOVED = ‘Removed’;

}
```

Another, preferred alternative to the example above is to retrieve string literals from an external table, such as custom settings or custom label. Use your own judgment – storing string values in custom settings and custom labels is particularly recommended when the value of the string may change often in the future (custom setting or custom label) or if the value of the string needs to be different for different countries / identifiable groups of users (custom setting).

##	SOQL formatting
Use UPPER CASE for all SOQL key words (SELECT, FROM, WHERE, AND, OR, IN, GROUP BY, ORDER BY, etc.)
Field and object names follow the names in data model. Standard fields and objects PascalCase, custom fields each word with upper case letter, words separated by underscore.
```java
List<Account> accounts = [SELECT Id, FirstName, My_Custom_Field__c FROM Account WHERE ShippingCity =: myVar];
```

#	Best Practices for Controllers and Controller Extensions
##	Enforce Sharing Rules in Controllers Unless Required
Like other Apex classes, all controllers and controller extensions run in system mode. Typically, we want a controller or controller extension to respect a user's organization-wide defaults, role hierarchy, and sharing rules. We can do that by using the ‘with sharing’ keywords in the class definition. 

Note: If a controller extension extends a standard controller, the logic from the standard controller does not execute in system mode. Instead, it executes in user mode, in which the profile-based permissions, field-level security, and sharing rules of the current user apply.

##	Evaluate Controller Constructors Before Setter Methods

Do not depend on a setter method being evaluated before a constructor. For example, in the following component, the component's controller depends on the setter for selectedValue being called before the constructor method:

```java
<apex: component controller="CustCmpCtrl">
<apex: attribute name="value" description="" type="String" required="true"
assignTo="{!selectedValue}">
</apex: attribute>
//...
//...
</apex: component>

public class CustCmpCtrl {
// Constructor method
public CustCmpCtrl() {
if (selectedValue != null) {
EditMode = true;
}
}

private Boolean EditMode = false;

// Setter method
public String selectedValue { get; set; }
}
```

Since the constructor is called before the setter, selectedValue will always be null when the constructor is called. Thus, EditMode will never be set to true.

##	Do Not Rely on Side Effects
Methods, including methods in a controller, action attributes, and expressions, may be called more than once. Do not depend on evaluation order or side-effects when creating custom methods in a controller or controller extension.

#	Best Practices for Visualforce Pages
##	Adding More than Two Child Components to pageBlockSectionItem
An <apex:pageBlockSectionItem> component can only have up to two child components. Sometimes, though, we want to add an extra child component. For example, we may want to add an asterisk before an <apex: outputLabel> and still display the associated input text field. We can do this by wrapping the asterisk and output label in an <apex: outputPanel> component, as follows:

```html
<!-- Page: -->
<apex:page standardController="Account">
    <apex:form>
        <apex:pageBlock title="My Content" mode="edit">
            <apex:pageBlockSection title="My Content Section" columns="2">
                <apex:pageBlockSectionItem >
                    <apex:outputPanel>
                        <apex:outputText>*</apex:outputText>
                        <apex:outputLabel value="Account Name" for="account__name"/>
                    </apex:outputPanel>
                    <apex:inputText value="{!account.name}" id="account__name" />
                </apex:pageBlockSectionItem>
            </apex:pageBlockSection>
        </apex:pageBlock>
    </apex:form>
</apex:page>
```

##	Ensure Consistent Support of Browser Buttons

Visualforce pages must support consistent use of browser buttons, including back and forward navigation buttons.  An indefinite amount of forward and navigation buttons should render Visualforce pages correctly without user intervention.

Pages with inconsistent navigation are typically due to the improper management of form variables and session information.

#	Best Practices for Static Resources
##	Display the Content of a Static Resource with the Action Attribute
We can use the action attribute on a <apex:page> component to redirect from a Visualforce page to a static resource. This functionality allows us to add rich, custom help to your Visualforce pages. For example, to redirect a user to a PDF:

Upload the PDF as a static resource named customhelp.
Create the following page:

```html
<apex: page sidebar="false" showHeader="false" standardStylesheets="false" action="{!URLFOR($Resource.customhelp)}">
</apex: page>
```

The  static resource reference is wrapped in a URLFOR function. Without that, the page does not redirect properly. This redirect is not limited to PDF files. You can also redirect a page to the content of any static resource. For  example, you can create a static resource that includes an entire help system composed of many HTML files mixed with JavaScript, images, and other multimedia files. As long as there is a single entry point, the redirect works. For example:

Create a zip file that includes your help content.
Upload the zip file as a static resource named customhelpsystem.
Create the following page:

```html
<apex:page sidebar="false" showHeader="false" standardStylesheets="false"
    action="{!URLFOR($Resource.customhelpsystem, 'index.htm')}">
</apex:page>
```

#	Best Practices for Test Classes
##	Ensure Minimum 75% Test Coverage

Make sure that all the apex class and trigger has minimum 75% code coverage.  Test classes must be complete by the end of the sprint in order for the code to be considered complete. Aim for 100% test coverage.

##	Separate Test Classes with `@isTest`
Test classes should be defined in separate files and use the `@isTest` annotation, since an apex class defined with `@isTest` does not counts towards code size limits.  For example:

```java
@isTest
private class TestHeloDevs {
static testmethod void testGreeting() {
		String strGreeting = HellpDevs.getGreeting();
		System.assertEquals(‘Testing’, strGreeting); 
}
}
```

##	Use Assertions

The test method should use System.assert() and System.assertEquals() to ensure that the test method is getting the expected output.
Example:

```java
@isTest
private class TestHeloDevs {
	static testmethod void testGreeting() {
		String strGreeting = HelloDevs.getGreeting();
		System.assertEquals(‘Testing’, strGreeting); 
}
}
```

Here, we are expecting that method HelloDevs.getGreeting() should return ‘Testing’ and if does not return ‘Testing’, then the test method will return an error.

##	Use System.runAs()
System.runAs(User) should be used when the testMethod needs to be run as a specific user .

```java
@isTest
private class TestAsUser {
	static testmethod void testAsUser() {
		User u = [SELECT Id from User LIMIT 1];
		System.runAs(u);
		// Code here will respect sharing model
}
}
```

##	Use StartTest() and StopTest()
StartTest() and StopTest() should be used in test method to run the test coverage under governor limits for test class.

```java
@isTest
private class TestAsUser {
static testmethod void testProcess() {
		//Do data set up here
		Insert new Account(name=’test’);
		
// Do your testing here
		Test.startTest();
		ProcessAcounts();
		Test.stopTest();

		// Do your asserts here
		System.assert(..);
}
}
```

##	Exercise Bulk Trigger Functionality
At a very minimum, ensure that the test class has sufficient test data (at least 200 records) to ensure that trigger works for bulk records.  

##	Do Not Rely on Org Data
The necessary data should be created in test classes, so the tests do not have to rely on data in a particular organization.  All test data should be created before calling the startTest() method.

#	Naming Standards
Names matter more to a Reader than to the Writer. Hence it is important for a developer to follow certain naming standards, especially when an Org is shared by different users and/or administrative groups to avoid user error and configuration mistakes while making changes. Also, to make it easier for the end users, it is advised to enter help text for a field that could be confusing to users.
Common naming problems that should be avoided are:
	Names with similar meanings or sound
	Names that are different by only one or two characters
	Names that use numerals
	Names that are misspelled 
	Names that appear arbitrary to the user, but no to the developer
	Hard-to-read characters
Imagine a user reading the name of a component – the user should be able to roughly understand the function of the component.
All components which are custom-developed for Syngenta should include the prefix “SYT_”.
The table below details a set of recommended guidelines for naming conventions of various Force.com components.
The naming standards refer to the API name. The label name (where applicable) should be a meaningful literal. It is within the remit of the Lead Developer’s role to enforce naming standards.

|Component| Naming Convention Guidelines |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Batch Job         | A valid name that describes the Batch job should be chosen and that should be followed by the word ?_Batch?. i.e. SYT_<ValidName>_Batch. In case the Batch file is specific to an Object, then the name of the Object should also be included in the name                                                                                                          |
|                   | SYT_<KeyObject><Functionality>_Batch                                                                                                                                                                                                                                                                                                                               |
|                   | SYT_<Functionality>_Batch                                                                                                                                                                                                                                                                                                                                          |
| APEX Class        | The following naming conventions are recommended for the three types of Classes:                                                                                                                                                                                                                                                                                   |
|                   | ?˙˙˙ Controller Class: SYT_<KeyObject><Functionality>_Controller                                                                                                                                                                                                                                                                                                   |
|                   | ?˙˙˙ Utility Class: SYT_<KeyObject><Functionality>_Utility                                                                                                                                                                                                                                                                                                         |
|                   | ?˙˙˙ Other: SYT_<KeyObject><Functionality>_Name                                                                                                                                                                                                                                                                                                                    |
| APEX Trigger      | All Syngenta Triggers are identified by a ?SYT_? prefix                                                                                                                                                                                                                                                                                                            |
|                   | The following naming convention is recommended:                                                                                                                                                                                                                                                                                                                    |
|                   | SYT_<KeyObject><Functionality>_Trigger                                                                                                                                                                                                                                                                                                                             |
|                   | SYT_<KeyObject><Functionality>_Trigger_WS (for web service triggers)                                                                                                                                                                                                                                                                                               |
| Custom Object     | All Syngenta custom objects begin with the prefix ? SYT_?, i.e.                                                                                                                                                                                                                                                                                                    |
|                   | SYT_<ObjectName>                                                                                                                                                                                                                                                                                                                                                   |
| Custom Fields     | All Syngenta custom fields start with a prefix ?SYT_?, i.e.                                                                                                                                                                                                                                                                                                        |
|                   | SYT_<FieldName>                                                                                                                                                                                                                                                                                                                                                    |
| Page Layouts      | All Syngenta  Page layouts start with ?SYT_?                                                                                                                                                                                                                                                                                                                       |
|                   | SYT_<Object><RecordType_or_PageLayoutReason>                                                                                                                                                                                                                                                                                                                       |
| Email Template    | The name of an Email template should include the purpose of the template and prefixed with the Object name. In case the email template is for a specific functionality, e.g. Approvals, then that should also be included in the template name. Thus, the recommended format is:                                                                                   |
|                   | SYT_<Object><ValidName>                                                                                                                                                                                                                                                                                                                                            |
| Profile           | Profiles should be named using the naming convention of:                                                                                                                                                                                                                                                                                                           |
|                   | <Profile> - <Usergroup><Region> (e.g. Sales Rep - US). In case the org is being used by users globally and if similar Groups exist globally, then the name of the global region should be prefixed to the Profile Name. The recommended format is:                                                                                                                 |
|                   | <Profile> - <Usergroup><Region>                                                                                                                                                                                                                                                                                                                                    |
| Record Types      | All record type API names should start with ?SYT_? in the following format:                                                                                                                                                                                                                                                                                        |
|                   | SYT_<Object>_<RecordTypeName>                                                                                                                                                                                                                                                                                                                                      |
| Reports           | All Report API Names will start ?SYT_? for generic shared reports.  Regional reports will start with the name ?SYT_xxxx_? where xxxx = region pneumonic (EAME/LATAM/APAC). If specific country reports the report name will start ?cni_xxxx_nn_? where nn = country ISO code.                                                                                      |
| Report Types      | The API name of all Syngenta custom report types must start with ?SYT_?                                                                                                                                                                                                                                                                                            |
| SControls         | Custom SControls are not permitted. Existing SControls should be replaced by Visualforce pages.                                                                                                                                                                                                                                                                    |
| Site              | Force.com Sites should be given a name that is intuitive and not very specific that it loses its ability to be scalable. If the site is being made for special functionality, then it should be post fixed with the name e.g. for a Partner Portal website, the Site Name should be post fixed with ?Partner Portal?. Thus the recommended naming format would be: |
|                   | SYT_<Site Name><Special Functionality>                                                                                                                                                                                                                                                                                                                             |
| Test Class        | The word Test should be prefixed to the test class. The remainder of the name of the class should be made similar to the Class that is being tested so that it is easy to pair the two together without diving into the code. Below are examples of test class names:                                                                                              |
|                   | SYT_Test<ValidName>Class for Apex classes                                                                                                                                                                                                                                                                                                                          |
|                   | SYT_Test<ValidName>VFClass - for VF Page and related classes                                                                                                                                                                                                                                                                                                       |
|                   | SYT_Test<ValidName>Trigger ? for Apex triggers                                                                                                                                                                                                                                                                                                                     |
| Validation Rule   | The name of the Validation should clearly summarize the action that the validation rule performs. Optionally once can include the object name in the start of the rule to be able to differentiate between the validation rules by objects on backups. Below is a recommended naming format for a Validation Rule:                                                 |
|                   | SYT_<Object Name><ValidName>                                                                                                                                                                                                                                                                                                                                       |
| Visual Force Page | The name of the visual force page should include the name of the object, any specific functionality provided by the page, and finally followed by the word ?Page?.                                                                                                                                                                                                 |
|                   | SYT_<KeyObject><ValidName>Page                                                                                                                                                                                                                                                                                                                                     |
| Outbound Messages | The outbound message should include the name of the system to which the message is being sent, the name of the Object associated to it and optionally include any key action that is related to the outbound message. Also, the name should be post fixed with ?OM? to depict that it is an Outbound Message. Below is the recommended format:                     |
|                   | SYT_<Name of External System><Object>OM                                                                                                                                                                                                                                                                                                                            |
| Workflow Rule     | The name of a workflow should include what the workflow does (short summary of the action steps) and should be prefixed with the name of the Object that the workflow is associated to. Below is the recommended name format:                                                                                                                                      |
|                   | SYT_<Object><Functionality>                                                                                                                                                                                                                                                                                                                                        |


#	Configuration Standards
In Syngenta, some of the configuration best practices which are encouraged are specified in this section. These are mainly the basis over which any configurations should be done.

| Component                   | Naming Convention Guidelines                                                                                                                                                        |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Custom Object               | ?˙˙ Every Custom Object should have a UniqueKey field.                                                                                                                              |
|                             | ?˙˙ This will be a Text 255, Unique, Case Insensitive field.                                                                                                                        |
|                             | ?˙˙ In case the record is created manually, a logic must be put in place to fire a workflow field update to populate this field.                                                    |
|                             | ?˙˙ All Objects must have a Country Picklist (that will use the Global Country Picklist). If not manually entered, a workflow should update the field to Createdby.User_Country__c. |
|                             |                                                                                                                                                                                     |
| Picklists and Custom Labels | Any translatable values must be either in a Picklist field or should be a Custom Label to enable translation via Translation Workbench.                                             |
| Page Layouts                | ?˙˙ All Text Area fields of an object must be put into a Single Column section in the layout.                                                                                       |
|                             | ?˙˙ If dependent picklists are driven by the Country picklist field, then the Country field should be on the top left of the page layout.                                           |
| Validation Rules            | All Validation Rules must have disable logic as below ?                                                                                                                             |
|                             | NOT( $Setup.Disable_Triggers__c.Validation_Rules__c) && CONTAINS($Setup.Disable_Triggers__c.Objects__c,'Account') )                                                                 |
|                             |                                                                                                                                                                                     |
| Workflow Rule               | All Workflow Rules and Process Builders should have the below disable logic ?                                                                                                       |
|                             | Not (Contains($Setup.DisableTriggers__c.Objects__c ,"Account"")&& $Setup.DisableTriggers__c.Workflows__c=True)"                                                                     |
|                             |                                                                                                                                                                                     |

Additional Points
•	Any Metadata should have a description in the following format:
[Country Prefix][User Story ref]Actual Description.

Note: Roles and Territory data will be uploaded via Data Loader by the DMI team. This will not be created via Configuration.