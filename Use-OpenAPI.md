# Introduction
This is a opinionated and condensed version of the [full documentation](https://learn.microsoft.com/en-us/aspnet/core/tutorials/getting-started-with-swashbuckle?view=aspnetcore-7.0&tabs=visual-studio).

# Setup Project
Install the swashbuckle package
```powershell
Install-Package Swashbuckle.AspNetCore
```

Configure your swagger file generation and UI.
```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(config =>
{
    // use endpoint method as operation id so that the generated client has well named functions
    config.CustomOperationIds(e => e.ActionDescriptor.RouteValues["action"]);

    // enable polymorphism to handle inheritance in contracts
    config.UseOneOfForPolymorphism();
    config.SelectDiscriminatorNameUsing(baseType => "TypeName");
    config.SelectDiscriminatorValueUsing(subType => subType.Name);

    // include xml documentation from API and contract assemblies to enrich the OpenAPI JSON file with documentation.
    var controllersXmlFilename = $"{typeof(OpenApi.AssemblyReference).Assembly.GetName().Name}.xml";
    config.IncludeXmlComments(Path.Combine(AppContext.BaseDirectory, controllersXmlFilename));

    var contractsXmlFilename = $"{typeof(Contracts.AssemblyReference).Assembly.GetName().Name}.xml";
    config.IncludeXmlComments(Path.Combine(AppContext.BaseDirectory, contractsXmlFilename));

    config.SupportNonNullableReferenceTypes();

    //...

    // only show swagger UI when working development
    if (app.Environment.IsDevelopment())
    {
       app.UseSwagger();
       app.UseSwaggerUI();
    }
});
```
Note that every project you use the `IncludeXmlComments` on you have to set the `GenerateDocumentationFile` flag in the project file to `true`  
![image](https://github.com/inur93/vormadal/assets/5747088/fc8c56a0-66d5-4138-b13a-91134cb2779f)

# Extend generated documentation
Swashbuckle supports using the xml comments see the examples [here](https://learn.microsoft.com/en-us/aspnet/core/tutorials/getting-started-with-swashbuckle?view=aspnetcore-7.0&tabs=visual-studio#xml-comments)

# Generate Client
There are many tools to generate clients from OpenAPI definitions. A common one (if not the most common) is NSwag.  
***Note that the documentation for the NPM package is not very detailed. Alternatively you can use the NswagStudio or one of the other alternatives mentioned on their [GitHub repo](https://github.com/RicoSuter/NSwag).***

## Using Visual Studio
By default Visual Studio only supports creating C# and Typescript client if your project is a dotnet project.
1. Right click on the project you want to add the client to and select `Add > Service Reference...`
2. Choose `OpenAPI` and click `next`
3. Set the path for the `swagger.json` or use the URL e.g `https://localhost:6011/swagger/v1/swagger.json`
4. Optionally specify a namespace, class name, change default code generation language and set additional code generation options
5. Click finish to generate the client.
   * if an error occurs you might have to install the following nuget packages manually and make sure the versions are compatible with the .Net version.
      * `NSwag.ApiDescription.Client`
      * `Microsoft.Extensions.ApiDescription.Client`
      * `Newtonsoft.Json`

## Using Node and Nswag
Using the [nswag NPM package](https://www.npmjs.com/package/nswag) is useful if you need to generate the client for a javascript project or something similar.

1. Install `nswag` first as a dev dependency
```bash
npm install nswag --save-dev
```
2. Add the following script to your `scripts` block
```json
"scripts": {
    "api": "nswag openapi2tsclient /Input:https://localhost:5011/swagger/v1/swagger.json /output:src/api/ApiClient.ts /className:ApiClient /template:axios"
}
```
3. Run the script using `npm run api` this will generate a Typescript client in `src/api/ApiClient.ts`

