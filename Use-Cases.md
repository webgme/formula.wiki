This document describe the use cases used to design the framework. 

# Basic Use Cases

### Use Case 1: Wellformedness constraints with checking and detailed problem reporting
* Constraints are expressed using the language of Formula 
* The constraints are described in the meta models
* With each constraint there is a specification what error is raised on the violation of the constraint  
* The Formula domains are generated from the meta model and the constraints
* The Formula models are generated form the models
* Formula model transformations are generated from the constraints and error specification 
* Formula checks the conformation of the models to the domains and is reported back to user
* Upon non-conformation the model transformations are executed the gather the errors and the violating model elements that are then reported back to the user

### Use Case 2: Model initializer constraints for easy model creation from scratch

### Use Case 3: Comparison of constraints on simple meta models using design space exploration
(This is a generalization of the SHARPS policy comparison.)

# Re-Use Cases:
### Use Case 4: GECODE

### Use Case 4: Drools Rules





  