```
using Sintef.Apos.Sif;

Console.WriteLine("Hello, lets build a simple SIF and save to aml-file");
var builder = new Builder();

var sif = builder.SIFs.Append("MyTestSif");
var inputDevice = sif.Subsystems.AppendInputDevice();
inputDevice.VoteBetweenGroups(1, 1);

var inputDeviceGroup = inputDevice.Groups.Append();
inputDeviceGroup.VoteWithinGroup(2, 2);

var initiatorComponent1 = inputDeviceGroup.Components.Append("TT-1001");
var initiatorComponent2 = inputDeviceGroup.Components.Append("TT-1002");

initiatorComponent1.Bypass_MaxAllowableBypassTime.Value = 48;
initiatorComponent2.Bypass_MaxAllowableBypassTime.Value = 24;

var logicSolver = sif.Subsystems.AppendLogicSolver();
logicSolver.VoteBetweenGroups(1, 1);

var logicSolverGroup = logicSolver.Groups.Append();
logicSolverGroup.VoteWithinGroup(1, 1);

var solverComponent1 = logicSolverGroup.Components.Append("M01");
solverComponent1.DiagnosticRequired.Value = "xxx";

var isValid = builder.Validate();
Console.WriteLine($"SIF is valid? {isValid}.");

if (isValid)
{
    var outputFilename = sif.SIFID.Value + ".aml";
    builder.SaveToFile(outputFilename);
    Console.WriteLine($"Result written to file {outputFilename}");
}
else
{
    foreach (var error in builder.Errors) Console.WriteLine($"[{error.Node.Path}] {error.Message}");
}
```