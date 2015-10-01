This document describe the use cases used to design the framework. 

# Basic Use Cases

### Use Case 1: Wellformedness constraints with checking and detailed problem reporting
* Constraints are expressed using the language of Formula 
* The constraints are described in the meta models
* With each constraint there is a specification what error is raised on the violation of the constraint  
* The Formula domains are generated from the meta model and the constraints
* The Formula models are generated form the instance models
* Formula model transformations are generated from the constraints and error specification 
* Formula checks the conformation of the models to the domains and is reported back to user
* Upon non-conformation the model transformations are executed the gather the errors and the violating model elements that are then reported back to the user


### Use Case 2: Model initializer constraints/transformations for easy model creation from scratch
* Constraints and Transformations are expressed using the language of Formula 
* The constraints and transformations are described in the meta models
* The Formula domains are generated from the meta model and the constraints
* Formula transformations are generated from the transformations (one to one copy?)
* The Formula partial models are generated form the instance models if there are any
* Formula will solve the constraints to create models that don't exist in the GME model and satisfies the constraints
* Formula will execute the transformations to create models that satisfies the constraints
* The generated models are merged back into the GME model.


### Use Case 3: Expressing behavioral/execution semantics of a language for validation/simulation
* The semantics are expressed using constraints and transformation in the language of Formula
* The semantics are described in the meta models
* The Formula domains are generated from the meta model, the constraints and the transformations
* The Formula models are generated form the instance models
* The transformations are executed to generate either traces or snapshots of the model at different stages of the execution
* The traces are brought back to the user
* The snapshots can be merged back to the model to visualize the states of the model during the execution


### Use Case 4: Comparison of constraints on simple meta models using design space exploration
(This is a generalization of the SHARPS policy comparison. This is a far shot... but the framework should not make it impossible to do such things.)
* There is a simple meta model described in GME that describe a very large design space
* This simple meta is then forked to create two specialized languages (`langA` and `langB`) that differ only in the constraints (`conA` and `conB`) used to limit the valid design space
* A Formula domain is generated from the meta model and the constraints of both languages
* To compare the the two languages Formula is to find examples models for `conA and !conB` and `!conA and conB`
* Based on which set of constraints Formula finds a valid model the relation of the languages can be derived



# Re-Use Cases:
These use cases are meant to describe possible reuse of the WebGME-Formula constraint evaluation framework in support for other languages. 

### Use Case r1: OCL
http://www.omg.org/spec/OCL/

### Use Case r2: Z3
https://z3.codeplex.com/

### Use Case r3: Drools Rules
http://www.drools.org/

### Use Case r4: GECODE
http://www.gecode.org/

### Use Case r5: SPIN (SPARQL Inference Language)
http://spinrdf.org/







  