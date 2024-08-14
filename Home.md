Welcome to the MtconnectTranspiler.CodeGenerators.ScribanTemplates wiki!

# Dependency Injection
```c#
namespace SomeNamespace.EmbeddedTemplates {
public void ConfigureServices(IServiceCollection services)
{
    services.AddScribanServices(builder =>
    {
        builder
            // Use the local "/Templates" directory to store ".scriban" files
            .UseTemplatesPath(Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Templates"))
            // If using embedded resources to store ".scriban" files, then provide the assembly
            .UseResourceAssembly(typeof(SomeType).Assembly, "SomeNamespace.EmbeddedTemplates")
            // Configure a Scriban ScriptObject capable of interpreting SysML comment contents into other formats.
            .AddMarkdownInterpreter("csharp_docs", new VisualStudioSummaryInterpreter())
            // Configure a Scriban ScriptObject capable of formatting strings into code safe formats.
            .AddCodeFormatter("csharp_formatter", new CSharpCodeFormatter());
    });

    // Additional services
}
}
```