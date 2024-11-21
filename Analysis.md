# Major Requirements
## Functional Requirements
1. File submission Management
   - Accepting ZIP files
   - GUI “file explorer” to find ZIP files

2. Java file processing
   - Files are structured and instantiated when uploaded to begin processing
3. Test Case Execution
   - Running test cases on the parsed file objects
4. Generate Reports
   - Generate .pdf reports
   - Reports contain test results with details
## Non-Functional Requirements
1. Performance
   - From submitting the file the receiving test results should complete in a reasonable time frame.
2. Accuracy
   - Tests and feedback provided should be in accordance with the rubric and produce correct results
# Use Cases
### Use Case 1: Process Java File Submissions
Actors: Instructor/Student (User)<br>
Description: Process a collection of java files submitted from a ZIP file, the user first provides the ZIP file containing the compressed files, then the ZipExtractor extracts the files, the SubmissionFolderBuilder organizes these extracted files into a SubmissionFolder Object. The JavaFileProcessor then processes the java files within each folder by parsing classes methods and interface declarations.

### Use Case 2: Run Test on Submissions
Actors: Instructor/Student (User)<br>
Description: Run a series of test on the processed java files; the user would start the process, then JavaFileSubmission objects in SubmissionFolder are executed performing runTests() on them.

### Use Case 3: Generate Reports
Actors: Instructor/Student (User)<br>
Description:  Generate PDF reports on the processed java file submissions; the DocBase contains the test results and the PDF generator creates a formatted report based on the breakdown of test results by class, methods and test outcomes for each submission.

### Use Case 4: Extract ZIP files
Actors: Instructor/Student (User)<br>
Description: Extract the ZIP files; the user uploads a ZIP file in the submission box, the ZipExtractor processes the file and extracts its contents.
# Target Students
