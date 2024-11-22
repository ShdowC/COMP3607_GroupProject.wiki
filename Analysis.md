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
