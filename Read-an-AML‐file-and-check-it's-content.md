using Sintef.Apos.Sif;

Console.WriteLine("Hello, lets read an aml-file and inspect the result");
var builder = new Builder();

var inputFileName = @"E:\SIF\Johan Sverdrup v2\FG\JS_FG_A-F.01a-064 v2.aml";
builder.LoadFromFile(inputFileName);

if (builder.Errors.Any())
{
    Console.WriteLine("The are some problems with this file.");
    foreach(var error in builder.Errors) Console.WriteLine($"[{error.Node.Path}] {error.Message}");
}

Console.WriteLine("This file contains the following SIFs");
foreach(var sif in builder.SIFs)
{
    Console.WriteLine($"SIFID: {sif.SIFID.Value}, Number of subsystems: {sif.Subsystems.Count()}");
    var firstSubsystem = sif.Subsystems.FirstOrDefault();
    if (firstSubsystem != null)
    {
        Console.WriteLine("The subsystem has the following attributes");
        foreach(var attribute in firstSubsystem.Attributes)
        {
            Console.WriteLine($"{attribute.Name}: {attribute.StringValue}");
        }
    }
}
