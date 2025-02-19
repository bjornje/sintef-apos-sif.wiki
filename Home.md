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
- Can be of the InputDeviceComponent, LogicSolverComponent of FinalElementComponent