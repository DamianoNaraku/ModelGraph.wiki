Knowing the internal structure is an essential prerequisite to use [templates](#).

The simplified structure of the project is shown here
[(Class diagram)](https://drive.google.com/file/d/1zRGCtKIpy9j7R1yQBDE66o5kmhVxLA2Y/view?usp=sharing)
This version is not showing atributes and methods, to see them please refer to the documentation inside the .ts code files.

The core class is the “ModelPiece”, which is supertype of any other class representing modeling concepts, containing all the common features and structures.
The features common to all modelPieces, but with different internal behaviours (for example the export of the
respective fragment of XMI/eCore text) were achieved by overriding or implementing the abstract methods inherited from the ModelPiece abstract class.
Every logical modelling concept is implemented through 4 classes: the common interface with "I" as prefix, the metamodel version with "M2" as prefix, the model version with the "M" prefix, and the Meta-Metamodel version with prefix "M3".
For example:
IClass, M3Class, M2Class, MClass.
Notable exceptions are the classes: MetaMetaModel, MetaModel, Model, and EEnum, EOperation, EParameter wich do not have a prefix since they only exist in M2.
**The MetaMetaModel of this project is not a real MetaMetaModel** and also have some class types that should not exist in M3 such as "M3Attribute", this is a choice made to easily provide a common inheritance for properties and styles of all M2Attributes.
The MetaMetaModel structure is readonly, but his instance-inheritable features are customizable to allow global changes in M2.

# Dependencies
## Server side
* Node.js 10.6.0
## Client side
* Angular/CLI 7.3.2
* Typescript 3.2.4
## Libraries
* jQuery 3.3 (MIT license) [9]
* sax.js 1.2.4 (ISC license) [5]
* stringSimilarity 3.0.0 (ISC license) [6]
* xml-js 1.6.11 (MIT license) [7]
* detect-zoom 1.0.2 (unlicensed) [8]