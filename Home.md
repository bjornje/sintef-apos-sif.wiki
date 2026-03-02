# Welcome to the sintef-apos-sif SDK

## The model
The SDK adopts the same struckture as the UML model of the APOS project.

SafetyInstrumentedFunction
> Subsystem
> > Group
> > > Group,
SISDeviceRequirements

### SafetyInstrumentedFunction
- Has a collection of Subsystems, which can be of type InputDeviceSubsystem, LogicSolverSubsystem or FinalElementSubsystem

### Subsystem
- Has a collection of Groups
- Votes MooN between members of the collection of Groups

### Group
- Has a collection of Groups and Components
- Votes MooN between members of the collection of Groups and Components

### SISDeviceRequirements
- Can be of type InputDeviceRequirements, LogicSolverRequirements of FinalElementRequirements

## Attributes
Each object in the model has a number of pre-defined attributes.
As an example, the SafetyIInstrumentedFunction has an attribute named MaxAllowableSIFResponseTime of type duration_seconds.

Each attribute have three ways of exposing the value.
- Value
- ObjectValue
- StringValue

### Value
Is the value delivered in the most natural type for this attribute. It can be of .NET Type **int?**, **double?**, **bool?** or **string**, ready to be used in your application.

### ObjectValue
Is the value delived in .NET Type **object**.

### StringValue
Is the value delived in .NET Type **string**. It is the value used inside the AML-file.

### OrderedListType
An attribute can also be defined a an ordered list of values. Ordered list atributes have four ways of exposing the values.
- Values
- ObjectValues
- StringValues
- Items

### Values
Is the values delivered in the most natural type for this attribute. It can be of .NET Type **IEnumerable\<int?>**, **IEnumerable\<double?>**, **IEnumerable\<bool?>** or **IEnumerable\<string>**.

### ObjectValues
Is the value delived in .NET Type **IEnumerable\<object>**.

### StringValues
Is the value delived in .NET Type **IEnumerable\<string>**. It is the value used inside the AML-file.

### Items
Is a collection of attributes that holds the values of the orderd list.
