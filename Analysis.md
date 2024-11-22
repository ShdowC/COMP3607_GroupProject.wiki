# Major Requirements
## Functional Requirements
1. _**File submission Management**_
   - The system shall accept only .zip files.
   - The system shall provide the user with a “file explorer” that allows them to browse their directories and locate desired zip files
2. _**Java file processing**_
   - The system shall extract and evaluate multiple student submissions  correctly and effectively.
   - The system shall evaluate multiple .java files per student submission.
   - The system shall properly handle error conditions such as missing files, empty files, wrong naming conventions etc.
3. _**Test Case Execution**_
   - The system shall run test cases on the parsed files to evaluate their correctness based on the assignment specification.
   - The system shall retrieve test results for a specific java file.
   - The system shall have a test suite to evaluate the systems performance.
4. _**Generate Reports**_
   - The system shall generate reports that contain test results of java files.
   - The system shall save the pdf files to the same folder as the java file evaluated.
   - The system shall generate .pdf reports tailored to each student submission providing valid and constructive feedback.
## Non-Functional Requirements
1. **_Performance_**
   - The system must accept the zip file, extract contents, process student submissions, and generate pdf reports in a reasonable time frame (no more than 10 seconds).
2. _**Accessibility**_
   - The system must be able to handle OS independent file handling.
3. _**Usability**_
   - The system provides an easy-to-use CLI and has detailed logs and descriptions indicating potential issues.
4. _**Storage**_
   - The system code must be saved to a Github repository.
5. _**Portability**_
   - The system can work on any platform (windows, mac, linux) as it uses the java virtual machine.
6. _**Accuracy**_
   - Tests and feedback reports provided must be in accordance with the rubric and produce correct results.
# Use Cases
### Use Case 1: Extract the submission files
Actors: Instructor/Student<br>
Description: The user using the CLI to provide the ZIP file and the output directory path chooses the file to be processed, the ZipExtractor processes the file using extractZipFile() whereby the contents are extracted into the specified directory path.

### Use Case 2: Building Submission Folder
Actors: Instructor/Student<br>
Description: The user would initialize the SubmissionFolderBuilder with a Test Subject object, then the SubmissionFolderBuilder validates the contents and structure within the folder. After validation the buildFolder() method then creates a SubmissionFolder object for further processing.

### Use Case 3: Parsing and analyzing the java files
Actors: Instructor/Student<br>
Description: Parse the files and extracts their classes, methods, attributes and interfaces for validation using JavaFileParser for each file in SubmissionFolder, the JavaFileParser is what extracts the classes, methods and attributes using the methods parseClassesFromFile() and parseMethodsFromFile(), to then pass the information back toJavaFileProcessor

### Use Case 4: Validate java submissions
Actors: Instructor/Student<br>
Description: validate a java file using the required specification, it uses the evaluateJavaFile() and checks the required classes, methods, attributes etc using the RequiredClassInfo, then the results are stored in TestResult

### Use case 5: Notify test observers of results
Actors: Instructor/Student<br>
Description: update/notify/give more information about the status of the processed results of the submission.

### Use Case 6: Generate Reports
Actors: User/Instructor<br>
Description:  Generate PDF reports which summarizes the details reports based on extracted classes, methods and interfaces form the student submission, first the GeneratorPdfReport gathers data from the TestResult and creates the summary of the elements (classes, methods and interfaces) and generated the .pdf report.

### Use Case 7: Managing the the observers
Actors: User/Instructor<br>
Description: The user would register a TestObserver object to the TestSubject using the addObserver() method. The user has the ability to deregister observers if need be using the removeObservers() method. Upon processing a submission folder the notifyObservers() method should be used to inform all registered observers that it has been processed.

### Use case 8: Evaluate and summary test results
Actors: User/Instructor<br>
Description: Provide a detailed summary of the java files test results which are stored in TestResult whereby getResultSummary() is used to obtain data in a user friendly format, it includes a breakdown of the classes, methods, attributes.

## Target Students
Students enrolled in Object-Oriented Programming I course are the target demographic since it is a Java centric course.