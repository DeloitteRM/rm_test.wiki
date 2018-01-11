[TOC]

# Introduction #

## Introduction ##

This document is not a technical design. The purpose of « AOL Commercial Operations – salesforce.com Development Standards » is to provide expectations and standards to implement new functionality in line with the following principles :

* Maintainability
* Upgradeability
* Performance
* Integrity and Error Prevention

These principles have been outlined in the « AOL Commercial Operations – Implementation Approach and Plan » pack as below :

![AOL Principles.png](https://bitbucket.org/repo/8kkR97/images/4064646791-AOL%20Principles.png)


In addition to the above four items, an additional development principle has been identified to function both as an enabler to the other four, and as a driver for clarity in the application:

* Build Quality and Consistency

Adherence to these principles and to the guidelines detailed in this document is required of all developers on the AOL Commercial Operations workstream.

## Intended Audience

The intended audience of this document is any developer or technical designer of salesforce.com applications at Syngenta, and in particular those working on the AOL Commercial Operations salesforce.com application.


For the purposes of this document, “Developer” is anyone who makes modifications to the Force.com “App Setup”, encompassing both configuration and customisation, and is not isolated to the sprint development team.

It is assumed that the reader has working technical knowledge of the Force.com platform. This document is not intended as Force.com training material, but as a guide to good development practice.

## Scope

This document is comprised of best practice guidelines based on salesforce.com experience of the authors and reviewers. It covers common practices, but not all implementation considerations have rules of thumb. Any configuration at Syngenta should follow established review processes with peers within the sprint team as well as the Global Solution Architecture Team to ensure good quality of implementation. This document does not contain guidelines on the following:

* Developer setup : tools setup, source control integration, check-in/check-out procedures
* In-depth coding style : this can be found in the related document « AOL Commercial Operations – Coding Standards »
* Force.com setup : this can be found in the related document 
* Usability best practice : this can be found in the related document


## Practical Applications of the Design Principles

### Org Maintainability

Org maintainability is by its own nature a qualitative measure. If the code and configuration are difficult to understand, debug, modify or upgrade, the Force.com org is not considered to be maintainable. The result will be more defects, slow issue resolution, inflexible staffing (if developers only understand their own implementation) and performance issues.

Many of the standards detailed out in the later chapters ensure repository maintainability. Some generic topics however are:

* **Commenting Standards:** Comments should be made, both in script and on the code instance itself, to explain what modification is made and the intention of the modification. Comments should also provide an audit trail or history of changes made. This will be detailed in a later chapter.
* **Configuration Rather than Customization**: In general, configured functionality is more maintainable than customized functionality (e.g. scripting). Later chapters will detail alternatives and describe when customization should be chosen instead of configuration.  In addition, later chapters will also describe when customization should not be undertaken.
* **Intuitive Structure:** Adhere to naming conventions (see Appendix) and structuring the configuration and script in a way that makes it easy to understand. This is relevant both for configuration and scripting.
* **Avoid Dead Code/Objects:** If script or configuration is no longer required, it should be removed.


### Upgradeability

In general, the less configuration and customization made to the solution, the more upgradeable it will be. However it is not realistic to be able to implement the solution out of the box; some configuration and customization will always be required. 

The following standards should be followed to ensure upgradeability:


* Develop a maintainable org (see above): This will make any custom upgrade activities feasible.
* Use declarative tools instead of script: 
    * Use Workflow instead of lengthy scripted processes.
    * Use configuration, including calculated fields, validation fields, defaults, picklists, dependent picklists etc. instead of script.
* Customization should be “supplemental”: 
    * Leverage as much out of the box as possible and package up the required customization outside of the existing functionality instead of making substantial changes directly to the out-of-box objects. This allows a clean upgrade of the out-of-box functionality, while not disturbing the custom development. 
    * Although Force.com fully supports the API and ensures that it is backwards compatible for several releases, it may change.  In addition, future upgrades may impact standard field names that can break custom scripts.
* Know when to create or modify objects
    * **Create** when there is no out-of-box equivalent that is a good match
    * **Modify** when you only need slight modifications to the out-of-box object. Note: The upgrade scripts may override modifications you have made to the object.


## Performance

Although certain performance issues are not apparent until the org is completely built and performance tested with real data volumes (under load on a production-comparable environment), there are certain proactive steps that can be taken to ensure a performing (and scalable) solution.

There are three major areas of “performance” a developer should keep in mind:

* **Database Performance:** Any search for, update of or insertion of data will hit the database. Developers need to minimize the quantity of these by avoiding unnecessary database operations and also ensure that the operations are optimal. Additional database considerations around performance are detailed below in the API Performance section.

* **Application Performance:** All logic performed consumes CPU resources wherever it runs. If VisualForce pages are used, view state size must be under the limit (135 KB) and the page size should be under 15MB. Larger page sizes affect the load times and hence the application performance. Best practices (as listed in Section 4.6) need to be followed for better performance of the application.

* **API Performance:**  Any operation that runs through the Force.com API will experience a delay in relation to native application functionality.  In addition to the inherent delay of running through the API, there are limits governing the number of API calls that can be made by given user on a given day.  To optimize performance and API calls, database operations should be grouped together and executed as one call rather than multiple individual calls.

### Integrity

Expect the unexpected result when developing. Developing with too many assumptions of what the data looks like and what the user is doing leaves the implementation open to issues, including broken functionality, performance issues, data corruption and a non-user-friendly experience. *Check all your assumptions before acting on them (“defensive coding”).*

In practical terms, this mostly means checking that you will have the data you need (at field or row level) and also that the infrastructure is running as expected (e.g. point-to-point integrations are up, etc). If your assumption holds, continue. If it doesn’t, handle the exception (error handling).

Many of the standards described in detail in later chapters are related to defensive coding and ensuring solution integrity.

### Error Prevention

A major component of the overall error handling approach is to prevent errors from occurring. There are important user aspects to consider when doing the technical design (and implementation) that will reduce the chances of an error occurring:

* Help the user to do the right thing
    * Intuitive UI
    * Ensure that the user only can do the right thing, e.g.
* Only show valid values in picklists (state model, dependent picklists, record types with relevant picklist options)
    * Only allow relevant fields for a given user to be editable
* Check that the user actually did the right thing
    * Some simple validation can be done at the field level.  Where the standard field validation is not sufficient, Apex triggers can be coded to catch anomalies (Note: the use of such triggers for validation should be used sparingly in conjuncture with the best practices on when to customize and what not to customize)


# Configuration Standards

For the purposes of this document, « Configuration » is taken to mean those changes to the application that are made via the point-and-click Force.com builder without custom coding or scripting. The following components are noted as being administered via this functionality :

* Data components (custom table/object, fields, relationships)
* Business logic components (workflows, validation rules, approval processes, security and permissions, formula fields)
* UI components (tabs, apps, views, layouts, reports, dashboards)

It is recommended that the majority of changes made to the application is conducted via configuration. Most configuration changes are compatible with future upgrades and do not typically compromise the integrity and performance of the application.

## Commenting Configuration

Whilst the commenting of custom code/script is dealt with in the “AOL Commercial Operations – Coding Standards” document, configuration should also be commented in any salesforce.com Syngenta application.

As a standard:

* Comment on the intent of object creation or modification. Explain what modification is being made and the business reason behind the modification.
* Include a reference to the User Story that drives the requirement for the modification or creation of the object, in the same comment
* Use the Description field of the object / field of the object, so it may be read in the metadata xml
* Keep a history of comments by adding the latest comment above the older ones
* Use this for any component that is added via configuration : objects, fields, validation rules, email templates, approval processes, etc.
* Always include help text whenever this is available, unless the field label makes this very obvious. Do not assume that the label will be obvious in other languages / business cultures.


### Naming Standards for Configuration

The naming standards for configuration are maintained, alongside the naming standards for custom components, in the Appendix.

## UI Layer

### Order your tabs by process sequence

Unless business requirements state otherwise, keep to a standard of ordering tabs by process sequence.

For instance, if an App is configured which includes Product (Seed and Crop), Opportunities, Account, Invoices and Orders, the tabs should logically follow the business process:

Product  Account  Opportunities  Order  Invoice

### Clone or create a new default page layout

As part of defensive coding, we need to defend against the assumption that the application will receive data in a certain format. An instance of this is data which is migrated / integrated which may not have a recognised record type.

Each Force.com org comes with a default page layout for each standard and custom object. Create a new page layout or clone this one to make a new default for reference.

### Page Layouts should control visibility, not security

Remember that removing a field on the page layout only restricts whether or not the user can see the field and its stored database value on the screen: it does not prevent the user from reporting off the data, exporting the data or interacting with the data via the API.

Always use field-level security to drive data safety on a field-by-field basis.


### Use the page layout to drive usability

A number of considerations need to be taken when driving the positioning of fields on page layouts and custom UI layers:

* **Group fields into logical sections:** Using Sections on page layouts, related information (fields) can be grouped together in logical sections.  In addition to allowing the user to find related information close together, it allows a user to expand and collapse sections to enhance their UI experience
* **Place dependent fields close to the controlling field:** When using dependent fields, place the controlling field and the dependent field as close to one another as possible.  If you decide to place the depending field next to the controlling field (i.e. you are using a two columned section on your page layout), ensure that all subsequent depending fields are placed to the right as well for consistency
* **Have the same set of standard buttons available:** Using the same set of buttons on each screen in the same location allows the user to build up a level of familiarity while navigating the application.  Try to achieve a level of consistency with the buttons displayed across objects and page layouts
* **Display the same related list fields across objects:** It is important for users to have a consistent look and feel. When representing an object (e.g. account, quote, contact etc) via a related list, make it look and feel the same no matter where in the application it is referenced. If possible, reuse the same fields displayed and ordering across the application
* **Deactivate non-required functionality:** Objects out of the box include a wide range of functionality and fields that can be accessed through buttons, shortcuts, and via regular page layouts. Some of these functions are very powerful and should be inactivated unless explicitly required to avoid unexpected operations that could have performance, data or functionality impacts

### Use picklists over text fields whenever possible – but avoid multi-picklists

Picklists are a useful field type to obtain greater data integrity.  They are also favourable when reporting off data.  Unless otherwise stated in the requirements, order picklists in alphabetical order, or with the most used options at the top.

Multi-select picklists are a useful field type, but harder to report on, as salesforce.com stores multi-picklist values as a continuous literal string of <value1>;<value2>;<value3>;<valuen>. In general, strive to avoid multi-select picklists where there is a need for reporting within the CRM application. 

## Business Logic Layer

### Data  Security – start with a private sharing model

For the Syngenta implementation, it is recommended not to rely on a public sharing model for development and data visibility. As the application is rolled out to new countries or groups of users, requirements for limitations to sharing of data could arise whether because of business or legal compliance.

Because of this, any functionality that relies on a public sharing model of any table other than those containing purely reference data is considered inflexible and should be avoided.

For sharing of data, it is considered a better solution to start with a private sharing model for each object, and drive data sharing via sharing rules or the role hierarchy as applicable. This helps reduce the number of accidentally granted access rights.

### Permission Sets vs Profiles

Profiles should be the main driver for object permissions, application access and APEX access in the application. Permission sets should be used to grant additional permission to modular aspects of functionality to groups of users who:

* Are not identifiable by role ;
* Are a subset of another group of users (not all of whom should have access to the extra functionality) ;
* Need temporary access to extra functionality only ;


## Data Layer
### Schema Extension – Considerations

When extending the data model for one or multiple objects, or creating new objects, the following considerations apply:
* Columns should not be used for anything other than what was intended
    * Create a new column if needed, rather than readapt an old one
* Standard object extension is preferrable to custom object creation
    * If there is a standard object where additional fields make sense to be added, extend the standard objects instead of creating a custom object.  This will simplify reporting as well as improve performance with large data volumes
    * Only normalise data when there is a full  business justification
    * This only applies if there is a good functionality fit between the new attributes and the overall standard object


# Customisation Guidelines

For the purposes of this document, « Customisation » is intended to mean all changes to the application that are not conducted via the native point-and-click Force.com builder tool(s). Customisation includes, but is not limited to, Visualforce Pages and Components, APEX Classes and Triggers, Controller Extensions and Custom Controllers as well as any AJAX pack contained in static resources.

As a general rule of thumb, customisation should be kept to a minimum as configuration decreases the dependence of the user on the developer ; is generally more maintainable ; and is mostly supported by future upgrades.

This document contains information about ways of working with customisation ; for more detailed information on format of coding and commenting please refer to the related document « AOL Commercial Operations – Coding Standards ».

## Table-Driven Design

It is expected that customisation in all AOL Commercial Operations force.com tools will be built according to table-driven designs.

Design a table-driven approach by:

* Decoupling program control data (variables, parameters) from the application logic (code) by placing them in external tables


![TableDrivenDesign-min.png](https://bitbucket.org/repo/8kkR97/images/3764614061-TableDrivenDesign-min.png)

This kind of design helps enhance the flexibility and maintanability of the system: any changes to the application logic that involves variable/parameter change would just require a change in external tables.


When building out a table-driven design in a force.com application, we recommend the use of native force.com data tables and features:

* Custom Settings
* Custom Labels
* Field Sets

Non-native tables (e.g. an error log table) can be created for the same purposes.

### Custom Settings
Custom settings provide developers a mechanism to deliver application metadata and associate this data at the organization, profile, and user level. Custom settings are configurable tables in Force.com which provide efficient programmatic access without the cost of database queries. This data can be used by Apex, VisualForce, formula fields, validation rules, and the Force.com Web services API.

Use Custom Settings to avoid code changes when the logic needs to be changed. For example a list of technical users for whom triggers should not apply can be stored in Custom Settings and can be used anywhere without consuming SOQL queries. When there is a need to add or edit the list, an administrator will be able to just edit the table (Custom Setting) and thus the code using these tables will not be affected.

It is particularly important for force.com development at Syngenta that custom settings are used to drive most business logic differences between countries. When countries use very similar business processes but different data-driven parameters, use Custom Settings to reduce the amount of similar code being created and allow the system more flexibility.

### Field Sets 

Field Sets are a set of fields that are used in VisualForce pages. Field sets can be configured by a Force.com administrator and thus customize VisualForce pages without any code change thus combining the ability to create a custom UI with the ability for end users to customize the application via configuration. 

Use Field sets when a VisualForce page requires different layouts for different users. Consider an example of a VisualForce page for Account search which returns Accounts when searched with an Account Name. The fields of the record being returned by the search can be controlled by the field sets configured by the administrator.

This can and should be used to avoid creating multiple Visualforce pages and components for each country, and ensure reusability of a smaller number of Visualforce pages.

## Deciding when to Customise

One of the implementation principles for Syngenta Force.com application builds is to limit the amount of scripting to as little as possible.

Consequently, whenever a feature can be implemented without using scripting, the script-less solution is preferred. Below are some examples where scripting is not recommended:

* **Flows on one object :** out-of-the-box workflow functionality should be used whenever workflows involving one data object are required. Workflows requiring actions on unrelated data objects, or related data objects not bound by a master-detail relationships can be considered candidates for scripting.
* **Validations :** cross-object validation is the only case where scripting should be considered. The Force.com platform provides powerful validation functionality on individual data objects, and those are to be preferred whenever possible
* **UI Layer :** use page layouts whenever possible – but consider Visualforce pages when one visualforce page that uses field sets to show different information to different users to avoid a large number of page layouts and record types.

![When to Customize.png](https://bitbucket.org/repo/8kkR97/images/1814659659-When%20to%20Customize.png)

## Defensive Coding

Defensive coding consists of challenging the set of assumptions used to design the code (e.g. expected values, functioning of interfaces).

Some assumptions are useful to take in order to reduce development time – but errors need to be handled whenever an assumption is taken. For instance, imagine that your code relies on an interface with an ERP system functioning correctly: whilst this assumption is useful when designing your solution, you should include error handling for scenarios when it may not be true.

Common practices of defensive coding to be adopted at Syngenta are:

### NULL variables

Do not presume a variable has a value. Before doing any logic based on the value of a variable, consider the fact that the variable may for some reason not hold a value at all. This is not as unrealistic as bugs in the code, infrastructural instability and migrated data are all sources of bad or missing data.

In order to handle this, the GSA/POT should be contacted to agree on a default value to use if the variable is found to be null. Default values should be stored in custom settings or a similar external table, so they can easily be changed by an administrator if needed.

### Empty Queries

Do not presume a row has been found. When a query is performed to retrieve a row, check that the row is actually found before any actions are performed against it. A way to do this is to get the record results length (e.g. if 
```
#!javascript

results.length == 0
```
)

In order to handle this, enclose any further actions inside an if  statement to check that results have been retrieved:

```
#!java

if (!SOQLresults.isEmpty()) {/*
*
*/}
```
### Unexpected values in conditional statements

Do not presume the value you expect to be evaluated in a conditional statement will be the correct one. Always use a “default” for switch-case statements or an “else” for if statements, even if just to raise an exception.

### Runaway Loops

A while loop will repeat itself as long as the condition in the while statement returns true. Unexpected values could result in endless loops which in the best case affects performance and in worst case can severely affect data.

Add logic to the while statement to check that it is behaving as expected and if it doesn’t, use “break” or raise an exception to get out of the loop.

* Make sure you have a value when you think you have a value.
* Make sure you have a record when you think you have a record.
* Make sure if you don’t (any of the above), that this exception is handled properly.