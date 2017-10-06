# Angular Template Usage

Using this solution is straightforward: simply include the index.html web resource on your entity form as you would a standard CRM HTML web resource.  Once the web resource loads, we can proceed with manipulating the entity form, making WebAPI calls, etc.

Samples of each are included in the [Samples](/jamesnovak/CrmSvcUtilTS/blob/master/Samples/) folder.

## Index.html
The index.html web resource can be very simple.  It follows the Angular model of tagging the ng-app and the ng-controller. Here is an example of an entire index.html file: 

	<html ng-app="app">
	<head>
		 <meta charset="utf-8" />
		 <script src="../../ClientGlobalContext.js.aspx" type="text/javascript"></script>
		 <script src="../../../../_static/_common/scripts/jquery-2.1.1.min.js" type="text/javascript"></script>
		 <script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.6.1/angular.min.js"></script>
		 <script src="Xrm.js"></script>
		 <script src="app.js"></script>
	</head>
	<body>
		<div ng-controller="mainCtrl"></div>
	</body>
	</html>   

This minimal bit of HTML is all we need to load the Angular libraries, our generated Xrm.js, and our app.js.  In our situation, we are using relative "virtual" folder paths in our web resource naming.  For example, "new_/entity/Xrm.js". This means that our reference to Xrm.js is in the same "folder" as index.html but we need to provide relative paths for the Client Context script that provides the Xrm.Page context.

Once complete, simply add the index.html web resource to the correct CRM form.

You can download a copy of the index.html sample here: [index.html](https://github.com/jamesnovak/CrmSvcUtilTS/blob/master/Samples/index.html)

## Xrm.ts/Xrm.js
Your Xrm.ts will render an Xrm.js via the TypeScript compiler, but we will discuss the TypeScript Xrm.ts.  This file is a bit more complex.  The Xrm.ts provides base TypeScript interfaces, classes, and methods that primarily focus on WebAPI calls.  All interfaces, classes, etc are contained within a common TypeScript module definition.   For example, using the Account system entity, our module would be named `MCS.Account`.

The interfaces outline the expected classes and their functional definition in TypeScript.  Our initial template includes the following predefined interfaces: 

### interface IRetrieveMultipleData<T>
Outlines methods for entity objects passed to the WebAPI calls. Each entity referenced in your script will implement this interface.

	export interface IRetrieveMultipleData<T> {
		'@odata.context': string,
		value: T[]
	}

### interface IWebApi
Outlines methods for the standard WebAPI methods

	export interface IWebApi {
		retrieve<T>(e: Entity, params?: IParams, formattedValues?: boolean): ng.IHttpPromise<T>;
		retrieveNext<T>(e: Entity, nextLinkUrl: string, formattedValues?: boolean): ng.IHttpPromise<T>;
		create<T>(e: Entity, formattedValues?: boolean, returnRecord?: boolean): ng.IHttpPromise<T>;
		retrieveMultiple<T>(e: Entity, params?: IParams, formattedValues?: boolean, returnRecord?: boolean): ng.IHttpPromise<T>;
		update<T>(e: Entity, route: string, id: string): ng.IHttpPromise<T>;
		remove<T>(e: Entity): ng.IHttpPromise<T>;
		fetch<T>(e: Entity, fetchXml: string, formattedValues?: boolean): ng.IHttpPromise<T>;
		setUrl(crmurl: string): void;
		getConfig(formattedValues?: boolean, returnRecord?: boolean): any;
	}

### interface IParams
Helper interface for passing parameters to the WebAPI calls.

	export interface IParams {
		$select?: string;
		$filter?: string;
		$orderby?: string;
		$top?: string;
		$expand?: string;
		[key: string]: string;
	}

### interface IUtils
Various helper methods used within the app.ts

	export interface IUtils {
		formatDate(dateVal: string): string;
		getFormattedValue(entity:any, attribute:string): string;
		isNullUndefinedEmpty(value: any): boolean;
		padLeadingZeros(num: number, precision: number): string;
		cleanGuid(guid: string, removeDashes?: boolean): string;
        reopenForm(entityName: string, entityId: string): void;
        MarkAllFieldReadOnly(): void;
	}

### interface IAttribName
Helper method for the attribute name vs escaped name required by the WebAPI call

	export interface IAttribName {
		name: string,
		api_name:string
	}

Each of these interfaces are implemented in the same Xrm.ts and are available to your app.ts.  

### Generated Entities 
An additional class abstract class Entity is included that each generated CRM entity will extend.

	export abstract class Entity {
		constructor(public route: string, public id?: string) { }
	}

Each entity selected for generation will include specific components.  Using Account as an example:

#### _interface extending `IRetrieveMultipleData<T>`_
This interface ensures that we have the proper format for the WebAPI retrieve calls

	export interface IAccounts extends IRetrieveMultipleData<IAccount> {}

#### _interface specific to the entity_
This interface defines what will be passed to the WebAPI service calls and what will be returned as the result.

	export interface IAccount {  
		[key: string]: string | number  
		preferredcontactmethodcodename?: number  
		emailaddress3?: string  
		...

#### _interface implementing all entity attributes_
The reason for two values is that the WebAPI calls expect Lookups to be formatted differently.  For example, below you see `slaid` and `_slaid_value`.  This class can be used for intellisense within your script, such as with an Xrm.Page.getAttrite() call.

	export class AccountAttributes {
		slaid: IAttribName = { name:"slaid", api_name:"_slaid_value" } 
		emailaddress3: IAttribName = { name:"emailaddress3", api_name:"emailaddress3" } 
		...

#### _class extending Entity_
This class will contain the data that is passed to the WebAPI methods for create, updated, etc.  It contains a constructor that initializes all relevant values.

	export class Account extends Entity {
		public address1_upszone:string;
		public address2_addressid:string;
		...
		constructor(initData?: IAccount) {
			super("accounts");
			if (initData == undefined) { return; } 
      			this.id = initData.accountid;
			...
You can download the Account example here: [Xrm.ts](https://github.com/jamesnovak/CrmSvcUtilTS/blob/master/Samples/Xrm.ts)
## app.ts/app.js
The app.ts will compile to app.js, just as the Xrm.ts/Xrm.js.  This contains the business logic that you would like to apply on the entity form. Continuing with the Account example, we might want to perform some simple operations on the CRM form like pre populating an attribute value or provide a complex user interface, such as aggregating data from related records.

The app.ts first requires setting up the containing module.  To keep things simple, our module declaration will match that of the Xrm.ts.  Continuing the Account example, we have:

    module MCS.Account

We next need to create a class that will wrap the work on the Account entity that will be instantiated by the Angular engine.  For a really simple example, we can create a class named account_entity.  This class will provide a constructor that Angular will invoke that provides objects we will need to do our work.  We can also set up some public fields on this class to make our work easier. With our Account, we have  

        export class account_entity
        {
                public entityName: string;
                public entityId: string;
                public crmUrl: string;
                public $webapi: IWebApi;    // A generated service for doing webapi calls against CRM
                public utils: Utils;

                constructor(public $scope?: any, public $http?: ng.IHttpService, public $interval?: ng.IIntervalService) {
                ...
                }
                ...
        }

The next step requires initialization of the angular app and controller, as with standard Angular scripts. This includes 

