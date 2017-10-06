In the wiki page [[Angular Template Reference]], we provided some detail and background on the default Angular based template. The template includes a general framework of scripts for making WebAPI calls while the plugin will generate entity specific classes and interfaces for strongly typed scripting using TypeScript. 

If this model works, then you should not need to make any changes to the template. If you would like to make updates, you can modify a copy of the template and use that version when generating your scripts.  Or, you can use the tool to generate output that just provides a bit of information about your entities!

## Template Structure and Syntax
A few different templating engines were investigated for this tool, but each had dependencies that were not portable. For example, Brendon initially wrote this templating tool as a windows application with a dependency on the [Typewriter](/frhagn/Typewriter) add in for Visual Studio.  So we could not deploy as a plugin. A few others were reviewed but nothing suited the portable need.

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

Our current implementation is a bit of a brute force approach for now.  Downstream, we plan on updating this syntax to add flexibility on looping. For example, if an attribute is a collection, such as an Array or List<>, we can iterate.

The `<template>` element provides a start and stop point for the overall parsing.  Each `<![CDATA[]]>` section serves as the placeholder for the output content, the generating context based on its current parent element.  Within each of the CDATA sections, you can place the property escape elements.  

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

The wiki page [[Template Reference]] provides a list of all Entity and Attribute Metadata properties available within your script.


## Properties Reference 
The list below provides a quick reference for the available Entity and Attribute metadata properties that are available for output via the template.  

## EntityMetadata attributes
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

## AttributeMetadata attributes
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