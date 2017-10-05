# Reference for the Toolbox Plugin and Template #
## Overview ##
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

This describes the general hierarchy used when rendering the EntityMetadata and AttrbuteMetadata output: the template is the root, with child entity elements, which contain child attribute list elements.  

The `<template>` element provides a start and stop point for the overall parsing.  Each `<![CDATA[]]>` section serves as the placeholder for the output content, the rendering context based on its current parent element.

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