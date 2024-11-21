# Design Patterns Used
# Conformance to SOLID
### Single Responsibility
* Classes responsible for java file submission, for the submission folder, to extract the zip file then parse and process the file and run test then generate the report pdf.

### Open Closed Principle
* Interfaces are used which allows functionality to be modularized, therefore additional functionality can always be implemented.

### Liskov Substitution
* Classes implement interfaces reducing the need for extension.

### Interface Segregation
* SubmissionComponent interface for running test on files and FileProcessor for processing the data in the file using the file path specified.

### Dependency inversion
* Super and child class objects can interchange and take advantage of polymorphism
# Class Diagram
//Link to class diagram