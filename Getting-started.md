# Get started using TAF 

1. Make sure you have a Java development environment installed (IDE). The preferred way of accessing TAF currently is through maven. If you are un-sure of what IDE to use, the IntelliJ community edition certainly is sufficient. 

## Adding dependency to TAF

### For maven supported IDE's:

2. Create a new project for your tests within your IDE. 

3. In your maven pom.xml file, add the followin dependency under the dependencies tag:

        <dependency>
               <groupId>com.github.claremontqualitymanagement</groupId>
               <artifactId>TestAutomationFramework</artifactId>
               <version>v1.0.1-beta74</version>
           </dependency>

### For non-maven projects:

2. Download the jar file that from this GitHub project.

3. Import the jar file as a dependency to your project.

## Setting up a test class

<img src="http://yuml.me/diagram/scruffy/class/[TestSet]^[MyTest|test()], [MyTest|test()]-1..*->[TestActions], [TestActions]->[WebInteractionMethods|navigate()+click()], [TestActions]->[NavigationMechanism[loggedIn()]], [NavigationMechanism[loggedIn()]->[LandingPage|DomElement]" >

4. Create a new class for your tests and make sure it extends the TestSet class of TAF.

5. Set up class management:
     
     import org.junit.*; 
     import org.junit.rules.TestName;
     import se.claremont.autotest.common.CliTestRunner;
     import se.claremont.autotest.common.Settings;
     import se.claremont.autotest.common.TestSet;
     
     public class MinaSidorTests extends TestSet {

         @SuppressWarnings("CanBeFinal")
         @Rule public TestName currentTestName = new TestName();
         private WebInteractionMethods web;
         
         @Before
         public void testSetup(){
             startUpTestCase(currentTestName.getMethodName());
             web = new WebInteractionMethods(currentTestCase);
             name = this.getClass().getSimpleName();
         }
         
         @After
         public void testTearDown(){
             wrapUpTestCase();
         }
         
         @AfterClass
         public static void ClassTearDown(){
             CliTestRunner.testRun.reporters.evaluateTestSet(CliTestRunner.testRun.currentTestSet);
             CliTestRunner.testRun.reporters.report();
         }
         
         @Test
         public void myFirstTest(){
             web.navigate("https://github.com/claremontqualitymanagement/TestAutomationFramework/");
             web.makeSureDriverIsClosed();
         }

     }

6. The myFirstTest() class is your first test. The first time you run it a folder called TAF will be created in your home directory. The TAF folder will also have a file called runSettings.properties. This file will hold your run settings, and may be altered.

7. Feel free to edit the test method, and add new ones. If you write the word 'web' and a dot you can then access all the web interaction methods. 

When more than one test case is run in the same test execution a summary report will also be created. Test run logs can be found in the TAF folder in your user home folder.

If you want to access test capabilities for REST, just 

     add RestSupport rest; 

at the top of the class (just like the WebInteractionMethods is declared with the web instance). Then add the instansiation in the @Before method, just like the web one. The same goes for file management, that is included through the 

     private FileTester file;
