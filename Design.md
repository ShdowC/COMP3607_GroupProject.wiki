# Design Patterns Used
## _Composite:_


The composite design pattern was used with the classes SubmissionComponent(component), JavaFileSubmission(leaf) and SubmissionFolder(composite). It allowed individual file submissions and folders containing file submissions to be treated uniformly and simplifies client code. Benefits of using this pattern include but are not limited to, loose coupling, reduced code duplication and scalability/extensibility. Code snippets of this design pattern in use can be seen below:

* The component(interface):
```java
public interface SubmissionComponent {
    String getName();

    void runTests();
}
```
* Leaf:
```java
public class JavaFileSubmission implements SubmissionComponent {

    private String name;
    private File file;
    private Map<String, RequiredClassInfo> requiredClassInfo = new HashMap<>();
    static List<TestResult> testResults = new ArrayList<>();
    private static final Logger LOGGER = Logger.getLogger(JavaFileSubmission.class.getName());
```
* Composite:
```java
public class SubmissionFolder implements SubmissionComponent {
    private String name;
    private List<SubmissionComponent> children = new ArrayList<>();
    private List<TestResult> testResults = new ArrayList<>();
```
## _Observer:_
The observer pattern was used with the following classes: TestSubject (Subject), TestObserver (Observer), JavaFileProcessor (Concrete Observer). Evaluator (Concrete Observer). The subject is used to notify the observers when the submission folder is built, updating them with its contents to be processed. Benefits of this pattern are loose coupling between subject and observers, dynamic behavior allows additions of observers at runtime and observers are notified of changes at real-time. Code snippets of this design pattern in use can be seen below:
* Subject:
```java
public class TestSubject {
    private List<TestObserver> observers = new ArrayList<>();
    private Set<String> processedFolders = new HashSet<>();

    public void addObserver(TestObserver observer) {
        observers.add(observer);
    }

    public void notifyObservers(List<SubmissionFolder> submissionFolders) {
        if (!processedFolders
                .containsAll(submissionFolders.stream().map(SubmissionFolder::getName).collect(Collectors.toList()))) {
            // Notify observers
            for (TestObserver observer : observers) {
                observer.update(submissionFolders);
            }
            // Add folders to processed set
            processedFolders
                    .addAll(submissionFolders.stream().map(SubmissionFolder::getName).collect(Collectors.toList()));
        }
    }
}
```
* Observer:
```java
public interface TestObserver {
    void update(List<SubmissionFolder> submissionFolders);
}
```
* Concrete Observers:
```java
public class JavaFileProcessor implements TestObserver {
    private static final Logger LOGGER = Logger.getLogger(JavaFileProcessor.class.getName());
    private JavaFileParser parser = new JavaFileParser();
```
```java
public class Evaluator extends JavaFileProcessor {
    public TestResult evaluateJavaFile(File javaFile, Map<String, RequiredClassInfo> requiredClassInfo) 
```
## _Strategy:_
The strategy pattern was used with the following classes: FileProcessor (Strategy),
JavaFileProcessor (Concrete Strategy), JavaFileParser (Concrete Strategy), SubmissionFolderBuilder (Context). The context delegates the different file processing to the two strategy classes that have their own implemented algorithm. Benefits of this pattern are that it simplifies maintenance since strategies are independent and is dynamic since strategies can be switched at runtime. Code snippets of this design pattern in use can be seen below:
* Strategy:
```java
public interface FileProcessor {
    void processFile(String filePath);
}
```
* Concrete Strategies:
```java
public class JavaFileProcessor implements TestObserver, FileProcessor {
    private static final Logger LOGGER = Logger.getLogger(JavaFileProcessor.class.getName());
    private JavaFileParser parser = new JavaFileParser();
```
```java
public class JavaFileParser implements FileProcessor{
    private static final Logger LOGGER = Logger.getLogger(JavaFileParser.class.getName());
```
* Context:
```java
public class SubmissionFolderBuilder {

    private TestSubject testSubject = new TestSubject();

    public void addObserver(TestObserver observer) {
        testSubject.addObserver(observer);
    }
```
# Conformance to SOLID
### Single Responsibility
* Each class is dedicated to handling a single responsibility. Classes were appropriately named and the classes that dealt with the same area (file extraction, pdf generation, file evaluation etc.) were grouped together and put in a folder with an appropriate name. An example of code that demonstrates this principle is the GeneratePdfReport class. This class defines a method that accepts a Student ID, a list of test results and the extracted student submission folder. It then creates a pdf report that includes the student id and test result information, within the student submission folder.
```java
public class GeneratePdfReport {
    private static final Logger LOGGER = Logger.getLogger(GeneratePdfReport.class.getName());

    public void generatePdfReport(List<TestResult> testResults, String studentId, File extractedFolder) {
        Document document = new Document();

        File pdfFile = new File(extractedFolder, "report.pdf");

        try {
            PdfWriter.getInstance(document, new FileOutputStream(pdfFile));
            document.open();
            document.add(new Paragraph("Student ID: " + studentId));
            for (TestResult testResult : testResults) {
                // Add a section to the PDF document for each Java class
                document.add(new Paragraph("Java Class: " + testResult.getJavaFile().getName()));
                document.add(new Paragraph("Result Summary: " + testResult.getResultSummary()));

                // Add any additional test results or details for each Java class
                // ...

                document.add(new Paragraph("---------------------------------------------------"));
            }
        } catch (DocumentException e) {
            LOGGER.log(Level.SEVERE, "Error generating PDF report", e);
        } catch (FileNotFoundException e) {
            LOGGER.log(Level.SEVERE, "Error generating PDF report", e);
        } catch (IOException e) {
            LOGGER.log(Level.SEVERE, "Error generating PDF report", e);
        } finally {
            document.close();
        }
    }
}
```

### Open Closed Principle
* Interfaces were used which allowed functionality to be modularized. Therefore additional functionality can always be implemented without having to change code in multiple unrelated areas. In other words, the codebase is open for extension but closed for modification. Some interfaces used were:
* TestObserver (used in the Observer design pattern):
```java
public interface TestObserver {
    void update(List<SubmissionFolder> submissionFolders);
}
```
SubmissionComponent (used in the Composite design pattern):
```java
public interface SubmissionComponent {
    String getName();

    void runTests();
}
```
### Liskov Substitution
* Classes implemented interfaces reducing the need for extension, simplifying code maintenance and ensuring classes behave consistently. Superclass objects can be replaced with subclass objects without negatively impacting other code. This can be seen in the classes which implement the Composite or Observer design pattern. 

### Interface Segregation
* SubmissionComponent interface for running test on files and FileProcessor for processing the data in the file using the file path specified.

### Dependency inversion
* All classes that implemented interfaces used all the methods from the interface reducing coupling and improving maintainability of the codebase.
* This can be seen in the JavaFileProcessor class that implements the TestObserver interface:
```java
public class JavaFileProcessor implements TestObserver {
    private static final Logger LOGGER = Logger.getLogger(JavaFileProcessor.class.getName());
    private JavaFileParser parser = new JavaFileParser();

    @Override
    public void update(List<SubmissionFolder> submissionFolders) {
        for (SubmissionFolder submissionFolder : submissionFolders) {
            // Process each child of the submission folder individually
            for (SubmissionComponent child : submissionFolder.getChildren()) {
                if (child instanceof JavaFileSubmission) {
                    JavaFileSubmission javaFileSubmission = (JavaFileSubmission) child;
                    File javaFile = javaFileSubmission.getFile();
                    // Process the Java file
                    List<String> classNames = processJavaFile(javaFile);
                    List<String> classMethodNames = processJavaMethods(javaFile);
                    List<String> classFieldNames = processJavaFields(javaFile);
                    // System.out.println("Class Names: " + classNames);
                    // System.out.println("Class Method Names: " + classMethodNames);
                    // System.out.println("Class Field Names: " + classFieldNames);
                }
            }
        }
    }
```
# Class Diagram
![COMP3607ProjectClassDiagram (1) drawio](https://github.com/user-attachments/assets/209efec3-1f92-4097-9f79-0250b400c6d2)
https://drive.google.com/file/d/1mOb09nYH4Oyj-Dua-DHlhS9iZB_PbxCO/view?usp=sharing