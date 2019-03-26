This needs to be done in two parts:
# Preparing to make the OData api call
This will be done using the `oDataResolver.FunctionResolver.GetValue` method. You can call this directly in the class with the function but it is recommended to add something like the following to your query and/or mutation classes. Replace `<>` with the values in the same position from your call to GetQueryType or GetMutationType. For the optional parameters the default is `null`.
```c#
public ODataObjectGraphType GetValue(
	ResolveFieldContext context,
	string function,
	Dictionary<string, object> parameters,
	bool firstResultOnly = false
)
{
	return this._oDataResolver.FunctionResolver.GetValue(
		context,
		function,
		parameters,
		<>,
		<>,
		<>,
		<>,
		<>,
		firstResultOnly
	);
}
```
# Adding the call to your destination class
Add a method to your class calling the method created above. Any objects returned will be of type `ODataObjectGraphType` and any collections will be `IEnumerable`s in c#. You will then need to change the resolved type to the version from the OData schema. In both options below you will need to pass in the base url used to generate the schema and the type from the odata schema without any prefix
* If you are creating the schema manually you can use the static method `ODataResolver.GetQueryGraphType(<BaseUrl>, <TypeName>);`
* If you are using GraphQL.Annotations add the GraphQL.OData.Annotations package, add <br/> `[return: ODataTypeInitializerAttribute(<BaseUrl>, <TypeName>)]` as an attribute of the method and make sure  `this.UpdateODataTypes();` is called from the constructor
  * Optional: You can create a new Attribute inheriting from ODataTypeInitializerAttribute which pre-filles the base url for quicker usage