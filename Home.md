# Welcome to the sintef-apos-sif SDK

## The model - Version 34
![alt](https://github.com/bjornje/sintef-apos-sif/blob/master/SIFEditor/Resources/APOS_SIF.png)

The SDK adopts the same struckture as the UML model of the APOS project.

SafetyInstrumentedFunction
> Group (representing a subsystem)
> > Group,
SISDeviceRequirements

### SafetyInstrumentedFunction
- Has a collection of Groups. Each Group represents a subsystem, which can be of type *input device subsystem*, *logic solver subsystem*, *final element subsystem* or *composite subsystem*. The Group of type *composite subsystem* can hold any type of component.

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

### Constraints
Some attributes accept only specific values.
As an example, the SafetyInstrumentedFunction has an attribute named SafetyIntegrityLevelRequirement of type SILLevel.
The allowed values are exposed in the static class v_SILLevel as constants easily accessible by intellisense when coding.
- v_SILLevel.SIL_1 = "SIL 1"
- v_SILLevel.SIL_2 = "SIL 2"
- v_SILLevel.SIL_3 = "SIL 3"
- v_SILLevel.SIL_4 = "SIL 4"
- v_SILLevel.SIL_0 = "SIL 0"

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
