# TS Helper Toolbox Plugin and Template Reference #

![TS Helper Utility](https://github.com/jamesnovak/CrmSvcUtilTS/blob/master/Documentation/ts_helper_main_list_item.png)

The TypeScript Helper Utility plugin consists of two primary components: the user interface for selecting 

## Plugin User Interface ##
Once you have everything set up, the plugin is fairly easy to use: load the list of the entities within the system, check entities for which scripts should be generated, and select Generate.

During the generation process, the plugin iterates over each selected entity and its list attributes and outputs the TypeScript result based on the selected template.  A default template has been provided that has been described on the wiki page [[Angular Template Usage]].  More on the syntax of the template below.

The following sections outline the UI elements and how to use them.
### Toolbar and Listview Options 
![TS Heler main toolbar](https://github.com/jamesnovak/CrmSvcUtilTS/blob/master/Documentation/ts_helper_main_ui_toolbar.png)
Most of the toolbar elements are self explanatory so we can cover them quickly.  Close Tab is the standard XrmToolbox close tab, while Load Entities does what it says, loading the entities using the active connection. 

Once loaded, the Check All and Check None links also do what they say, toggling all items in the list checked or unchecked.  To the far right, the GitHub link takes you to the this wiki [[Home]] page.

The listview will group the entities by either System or Custom entity.  You can filter the list by typing in the filter toolbar textbox.  This filter is fairly simple, just checking whether the Display Name of the entity contains the text entered.  You can also sort on each of the columns in the listview, but the list will remain grouped by System vs Custom entity.  

The listview supports single selection but you can check multiple items using the checkboxes to the left.  On the bottom right, you will see a summary of the items that have been checked from the main listview labeled Checked Items.  This is just to make things easy to track if your system contains a large amount of entities.

The main user interface:
![Main TS Helper User Interface](https://github.com/jamesnovak/CrmSvcUtilTS/blob/master/Documentation/ts_helper_main_ui.png)

### Actions!

The toolbar provides 2 options for generating that should be pretty self explanatory: *Generate Checked* or *Generate Selected*.  *Generate Checked* will generate the items listed in the Checked Items list.  
> Note that the processing is relatively fast but a large number of selected items may take some time, depending on your machine.  

If you choose *Generate Selected*, the plugin will generate your template for only the currently highlighted item in the list whether it's checked or not.  This is just a shortcut to generate a single item without having to uncheck the rest of your list.  You can also generate your script for a single item by double clicking the row in the listview. 

Once generated, your results will show in a simple dialog.  Here you can review the generated output to ensure everything looks good.
![TS Helper Results](https://github.com/jamesnovak/CrmSvcUtilTS/blob/master/Documentation/ts_helper_rendered_results.png)

From here, Copy will place the results on your clipboard while Save will allow you to save to a file, and OK to close the dialog.

The Logging Results tab will show the logger output if Logging Level is not set to None.

### Filter and Project Settings 
Additional options are available to the top right of the main screen, divided between Filter and Project settings.  
Filter settings allow you to be more selective about which entities to load and Process.
* **Entity Types**: filter both on initial load of the entities from CRM and during processing. Either System Only, Custom Only or Both.
* **Entity  Filters**: Additional filters on which entities to process.  This is a collection of filter criteria that allow you to specify a `Filter Match` rule and `Filter Text`.  You can choose a `Filter Match` of exact match, Contains, Begins/Ends with, or a regular expression. The matching is case insensitive.

![TS Helper Entity Filters](https://github.com/jamesnovak/CrmSvcUtilTS/blob/master/Documentation/ts_helper_entity_filters.png)

* **Attribute Filters**:  Attribute filters operate exactly like Entity Filters.  They might be more useful, such as if you wish to exclude all attributes of a particular publisher. For example, you can filter with a `Filter Text` of `adx_` and a `Filter Match` of `StartsWith` to exclude all Adx portal attributes. A default set of system attributes have been added.

Project Settings allow you to specify some additional output values and control processing. 
* **Logging Level**: Outputs some detailed logging if needed for template processing. 
* **Module Name**: This is the default module name output in your Xrm.ts
* **Module Notes**: Allows for a short description to be included with the Module name
* **Retrieve As If Published**: This is applied on the SDK call when retrieving the entity metadata
* **Script Template**: The current template that will be applied when generating the script.  On load of the plugin, the default template is downloaded into the plugin folder.  You can change this template if you have updates and the plugin will use your updates on the next generate run

## Template syntax
A few different templating engines were investigated for this tool, but each had dependencies that were not portable.  For example, the initial tool used in templating was the Typewriter add in for Visual Studio.  This of course meant that we could not deploy as a plugin.  A few others were reviewed but nothing suited the portable need.

So we wrote a very simple template model that relies on Xml and some regular expressions to get this done. The template itself is an Xml file with a simple structure:  

     <template>  
         <![CDATA[ ]]>  
        <entity>  
                <![CDATA[ ]]>  
                <attribute_list><![CDATA[ ]]></attribute_list>  
                <![CDATA[]]>  
        </entity>  
        <![CDATA[ ]]>  
    </template>  

This describes the general hierarchy used when generating the EntityMetadata and AttrbuteMetadata output: the template is the root, with child entity elements, which contain child attribute list elements.  

The `<template>` element provides a start and stop point for the overall parsing.  Each `<![CDATA[]]>` section serves as the placeholder for the output content, the generating context based on its current parent element.

Some hard wired properties available from the settings  
`{#module_name#}`  - name of the parent script module
`{#module_notes#}`  - description of the template contents

Entity metadata property escape syntax
Eac 
{#ent (property)#}      - raw property name.  Ex: {#ent(IsSLAEnabled)#}

// Entity metadata property escape syntax
{#attr (property)#}      - raw property name.  Ex: {#ent(AttributeType)#}

// Both Entity and Attribute metadata objects support these escape methods
{#attr upper(property)#}, {#ent upper(property)#}
{#attr lower(property)#}, {#ent lower(property)#}
{#attr title(property)#}, {#ent title(property)#}

// attributes have some special outputs
{#attr dt(AttributeType)#} - data type converted to script data type.  
                        NOTE: only applies to the attribute property of AttributeType which is an AttributeTypeCode 

{#attr api(SchemaName)#} - requires special formatting for the WebAPI calls to work
                         NOTE: only applies to the attribute SchemaName



EntityMetadata attributes
* ActivityTypeMask
* Attributes
* AutoRouteToOwnerQueue
* CanTriggerWorkflow
* Description
* DisplayCollectionName
* DisplayName
* EntityHelpUrlEnabled
* EntityHelpUrl
* IsDocumentManagementEnabled
* IsOneNoteIntegrationEnabled
* IsInteractionCentricEnabled
* IsKnowledgeManagementEnabled
* IsSLAEnabled
* IsBPFEntity
* IsDocumentRecommendationsEnabled
* AutoCreateAccessTeams
* IsActivity
* IsActivityParty
* IsAuditEnabled
* IsAvailableOffline
* IsChildEntity
* IsAIRUpdated
* IsValidForQueue
* IsConnectionsEnabled
* IconLargeName
* IconMediumName
* IconSmallName
* IsCustomEntity
* IsBusinessProcessEnabled
* IsCustomizable
* IsRenameable
* IsMappable
* IsDuplicateDetectionEnabled
* CanCreateAttributes
* CanCreateForms
* CanCreateViews
* CanCreateCharts
* CanBeRelatedEntityInRelationship
* CanBePrimaryEntityInRelationship
* CanBeInManyToMany
* CanEnableSyncToExternalSearchIndex
* SyncToExternalSearchIndex
* CanModifyAdditionalSettings
* CanChangeHierarchicalRelationship
* IsOptimisticConcurrencyEnabled
* ChangeTrackingEnabled
* CanChangeTrackingBeEnabled
* IsImportable
* IsIntersect
* IsMailMergeEnabled
* IsManaged
* IsEnabledForCharts
* IsEnabledForTrace
* IsValidForAdvancedFind
* IsVisibleInMobile
* IsVisibleInMobileClient
* IsReadOnlyInMobileClient
* IsOfflineInMobileClient
* DaysSinceRecordLastModified
* MobileOfflineFilters
* IsReadingPaneEnabled
* IsQuickCreateEnabled
* LogicalName
* ManyToManyRelationships
* ManyToOneRelationships
* OneToManyRelationships
* ObjectTypeCode
* OwnershipType
* PrimaryNameAttribute
* PrimaryImageAttribute
* PrimaryIdAttribute
* Privileges
* RecurrenceBaseEntityLogicalName
* ReportViewName
* SchemaName
* IntroducedVersion
* IsStateModelAware
* EnforceStateTransitions
* EntityColor
* Keys
* LogicalCollectionName
* CollectionSchemaName
* EntitySetName
* IsEnabledForExternalChannels
* IsPrivate
* UsesBusinessDataLabelTable
* IsLogicalEntity
* MetadataId
* HasChanged
* ExtensionData

AttributeMetadata attributes
* AttributeOf
* AttributeType
* AttributeTypeName
* ColumnNumber
* Description
* DisplayName
* DeprecatedVersion
* IntroducedVersion
* EntityLogicalName
* IsAuditEnabled
* IsCustomAttribute
* IsPrimaryId
* IsPrimaryName
* IsValidForCreate
* IsValidForRead
* IsValidForUpdate
* CanBeSecuredForRead
* CanBeSecuredForCreate
* CanBeSecuredForUpdate
* IsSecured
* IsRetrievable
* IsFilterable
* IsSearchable
* IsManaged
* IsGlobalFilterEnabled
* IsSortableEnabled
* LinkedAttributeId
* LogicalName
* IsCustomizable
* IsRenameable
* IsValidForAdvancedFind
* RequiredLevel
* CanModifyAdditionalSettings
* SchemaName
* IsLogical
* InheritsFrom
* SourceType
* MetadataId
* HasChanged
* ExtensionData