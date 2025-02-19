# Welcome to the sintef-apos-sif SDK

## The model
The SDK adopts the same struckture as the UML model of the APOS project.

SIF
> SIFSubsystem
> > Group
> > > Group,
SIFComponent

### SIF
- Has a collection of SIFSubsystems, which can be of type InputDeviceSubsystem, LogicSolverSubsystem or FinalElementSubsystem

### SIFSubsystem
- Has a collection of Groups
- Votes MooN between members of the collection of Groups

### Group
- Has a collection of Groups and Components
- Votes kooN between members of the collection of Groups and Components

### SIFComponent
- Can be of type InputDeviceComponent, LogicSolverComponent of FinalElementComponent

## Attributes
Each object in the model has a number of pre-defined attributes.
As an example, the SIF has an attribute named MaxAllowableResponseTime of type Seconds.

Each attribute have three ways of exposing the value.
- Value
- ObjectValue
- StringValue

### Value
Is the value delivered in the most natural type for this attribute. It can be of .NET Type **int**, **double**, **bool** or **string**, ready to be used in your application.

### ObjectValue
Is the value delived in .NET Type **object**.

### StringValue
Is the value delived in .NET Type **string**. It is the value used inside the AML-file.


