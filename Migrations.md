This page contains instructions for migrating to new version of the library.

## v0.7

#### P2P generator (in the same solution)

In this case, when migrating from previous versions, you need to add
an attribute to the ProjectReference of the generator.

```diff
     <ProjectReference Include="..\Sample.Generator\Sample.Generator.csproj"
+                      OutputItemType="CodeGenerationRoslynPlugin"
                       PrivateAssets="all" />
```

An example migration was done on the Sample project: https://github.com/AArnott/CodeGeneration.Roslyn/commit/f69346b57e027e8fdd7a33cbfed6080e376c14cd?diff=unified

#### NuGet generator consumer

As you'd not be able to manually fix an external nuget, we've provided a migration path. As it is, using older NuGet-distributed generator (plugin) should work with v0.7, although a `CGR1002` warning will be raised.

To fix this warning, you need to add its warning code to the list of ignored warnings, see an example below:
```xml
<Project>
  <!--...-->
  <PropertyGroup>
    <!--...-->
    <!-- Ignore CGR1002 because it's expected to be raised by legacy generators -->
    <MSBuildWarningsAsMessages>$(MSBuildWarningsAsMessages);CGR1002</MSBuildWarningsAsMessages>
  </PropertyGroup>
</Project>
```

Example usage is in Tests: https://github.com/AArnott/CodeGeneration.Roslyn/blob/dadd6396e0a3d5968ba3de12fc2dcbb12a1fc995/src/CodeGeneration.Roslyn.Tests/CodeGeneration.Roslyn.Tests.csproj#L9

#### NuGet generator publisher

To migrate your generator plugin to the new version, follow these steps:
- **TODO**