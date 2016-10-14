Comes from the word "Entwine". Twine is a framework for MSBuild projects that allow for customization and globalization of settings.

### Why Should I use Twine?
* Centralize all your MSBuild props, targets, and settings.
     * Want to change your projects to build to a particular .NET Framework version in one line?
* Allow injection of customizations into your build process.
     * Want all your assemblies versioned using a common AssemblyInfo?
     * Missing dependencies when you publish your webapplication?
     * Want to have code sign occur when at the end of the build when compiling locally?
* Declare reusable MSBuild properties.
* No longer need add Configuration (Debug/Release/ect..) and Platform (x86/x64/AnyCpu) settings to each new solution.
* Declare different build settings for each project type and conduct logic specific to those projects.
* Common assembly information centralized to one location.
* Versioning is centralized to one location.

### The components of an MSBuild project using Twine
Below is a sample MSBuild project which has been updated to use the Twine props, settings, and targets.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="4.0" DefaultTargets="Build" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <Import Project="$(BranchRoot)\Build\MSBuild\Props\Twine.Environment.props" />
  <PropertyGroup>
    <Configuration Condition=" '$(Configuration)' == '' ">Debug</Configuration>
    <Platform Condition=" '$(Platform)' == '' ">AnyCPU</Platform>
    <ProductVersion>
    </ProductVersion>
    <SchemaVersion>2.0</SchemaVersion>
    <ProjectGuid>{5A859DC3-3BCD-48F4-AABE-0C0FD91A21E6}</ProjectGuid>
    <OutputType>Library</OutputType>
    <AppDesignerFolder>Properties</AppDesignerFolder>
    <RootNamespace>YourProject</RootNamespace>
    <AssemblyName>YourProject</AssemblyName>
    <TargetFrameworkVersion>v4.5.2</TargetFrameworkVersion>
    <FileAlignment>512</FileAlignment>
    <ProjectTypeGuids>{3AC096D0-A1C2-E12C-1390-A8335801FDAB};{FAE04EC0-301F-11D3-BF4B-00C04F79EFBC}</ProjectTypeGuids>
    <SccProjectName>SAK</SccProjectName>
    <SccLocalPath>SAK</SccLocalPath>
    <SccAuxPath>SAK</SccAuxPath>
    <SccProvider>SAK</SccProvider>
  </PropertyGroup>
  <Import Project="$(SettingsPath)\Twine.Common.Build.settings" />
  <ItemGroup>
    <Reference Include="Microsoft.Practices.Unity.Interception">
      <HintPath>$(PublicPath)\Microsoft\Unity Interception\2.1.505.2\Microsoft.Practices.Unity.Interception.dll</HintPath>
    </Reference>
    <Reference Include="Microsoft.Practices.Unity.Interception.Configuration">
      <HintPath>$(PublicPath)\Microsoft\Unity Interception\2.1.505.2\Microsoft.Practices.Unity.Interception.Configuration.dll</HintPath>
    </Reference>
  </ItemGroup>
  <ItemGroup>
   <Compile Include="$(CommonAssemblyInfoPath)\CommonAssemblyInfo.cs">
       <Link>Properties\CommonAssemblyInfo.cs</Link>
    </Compile>
    <Compile Include="Properties\AssemblyInfo.cs" />
  </ItemGroup>
  <Import Project="$(MSBuildBinPath)\Microsoft.CSharp.targets" />
  <Import Project="$(TargetsPath)\Twine.Common.targets" />
</Project>
```

**<Import Project="$(BranchRoot)\Build\MSBuild\Props\Twine.Environment.props" />**
This imports the global properties.  These properties are used by all common targets and settings.  BranchRoot in this case is an environment variable to the root of your branch.  For example, when you have the following branch mapped locally:  SET BranchRoot = "C:\TFS\Main".  Depending on your needs, the Build folder can be centralized to your entire source tree or each branch can have their own settings.  You also have the option of referencing the Twine.Environment.Props directly if your Twine is centralized and not branch specific.  You just have to make sure everyone is mapping their TFS or GIT repo consistently.  If you do decide to use BranchRoot, this project will make working out of multiple branches easier:
https://github.com/Wind010/BranchSwitcher

```xml
<Import Project="$(SettingsPath)\Twine.Core.Build.Settings" />
```
This allows you to predefine your properties for specific Configuration|Platform property groups.  Specific build settings files can be created that are appropriate for your categories of projects.  For example, you want specific settings code analysis rules for these projects which belong to a specific feature.  This can be a template used for other project build settings. Common settings are declared in Twine.Common.Build.settings and can be overriden by the importing setting.

```xml
<Compile Include="$(CommonAssemblyInfoPath)\CommonAssemblyInfo.cs">
```
This is the common assembly info which contains all the common attributes for the project.  This can be product specific, or company specific.  All the duplicate code in the AssemblyInfo.cs or .vb can be abstracted out to here.  The existing AssemblyInfo.cs/.vb for each project should contain what is specific only to that project.  This CommonAssemblyInfo.cs/.vb allows for consistent and global versioning.

```xml
<Import Project="$(TargetsPath)\Twine.Common.targets" />
```
This is the location or file to inject your common targets.  These can range from after build copies to code signing.  Perhaps you are missing dependencies in your web publish?  This is the location to add a custom target to resolve those references.


