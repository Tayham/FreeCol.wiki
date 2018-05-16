# Taylor Hamilton, Tyler Howard, Aman Patel, Matt Krause

![Free Col](https://images.sftcdn.net/images/t_optimized,f_auto/p/54aff78a-9b28-11e6-b8c3-00163ed833e7/1667979203/freecol-screenshot.jpg)


# COSC 442 - Final Project

# Software Quality Assurance Plan


Version: (10)	Date: (05/14/2018)

Document History and Distribution


Revision History

Revision #: 1  
Revision Date: 4/30/2018  
Description of Change: Refactered SimpleZipped Animation.    
Author: Taylor Hamilton


Revision #: 2  
Revision Date: 5/1/2018  
Description of Change: Refactored code using SonarLint and Unnecessary Code Detector.    
Author: Aman Patel


Revision #: 3  
Revision Date: 5/2/2018  
Description of Change: Reformmatted Code for Easier Reading. Ran JArchitect and Generated a Report. Ran CodePro Audit and fixed some minor issues.     
Author: Taylor Hamilton


Revision #: 4  
Revision Date: 5/7/2018  
Description of Change: Used SpotBugs, UCDetector, SonarLint to refactor classes.  
Author: Matt Krause


Revision #: 5  
Revision Date: 5/8/2018  
Description of Change: Added documentation for lone semicolon's in if statements and for loops.    
Author: Taylor Hamilton, Aman Patel


Revision #: 6  
Revision Date: 5/9/2018  
Description of Change: Refactored common.sound.package, common.util.package, and method names.   
Author: Tyler Howard


Revision #: 7  
Revision Date: 5/11/2018  
Description of Change: Refactored classes in models package using the built-in eclipse cleanup tool.  
Author: Taylor Hamilton


Revision #: 8  
Revision Date: 5/12/2018  
Description of Change: Created test cases for a few classes in the model package using code pro.  
Author: Aman Patel


Revision #: 9  
Revision Date: 5/13/2018  
Description of Change: Refactored packages common.resources and common.option. Also generated regression tests for model package using randoop.  
Author: Tyler Howard

Revision #: 10  
Revision Date: 5/14/2018  
Description of Change: Added the mountain creation feature which allows the user to create a mountain on a flat tile in the world.
Author: Matt Krause


Table of Contents

1. Introduction	
2. Test Items	
3. Features To Be Tested	
4. Features Not To Be Tested	
5. Approach	
6. Pass / Fail Criteria	
7. Testing Process	
8. Environmental Requirements	
9. Change Management Procedures	




# 1. Introduction
The Introduction section of the Software Test Plan (STP) provides an overview of the project and the product test strategy, a list of testing deliverables, the plan for development and evolution of the STP, reference material, and agency definitions and acronyms used in the STP.

The Software Test Plan (STP) is designed to prescribe the scope, approach, resources, and schedule of all testing activities. The plan must identify the items to be tested, the features to be tested, the types of testing to be performed, the personnel responsible for testing, the resources and schedule required to complete testing, and the risks associated with the plan.

## 1.1 Objectives 
The objectives of the testing activites being conducted are to use quantitative, technical and practical testing methods and tools to improve the overall quality of this large scale project and to test some of the components in order to ensure proper functionality. Deliverables include higher quality code and a new feature implemented into the software. 

## 1.2 Testing Strategy 
See [Test Plan Steps](https://github.com/Tayham/FreeCol/wiki/Test-Plan---Steps)

## 1.3 Scope 

Due to the large size and complexity of the code base, our team determined that we should divide the packages between us equally (See [Packages Per Member](https://github.com/Tayham/FreeCol/wiki/Packages-Per-Member)). Each member would then investigate their respective packages to determine whether their packages should be contained within the scope of testing. Once this process was concluded we determined to limit our scope to mainly the models package due to the high cyclomatic complexity and the high amount of references to the package.

## 1.5 Definitions and Acronyms 
N/A   

# 2. Test Items
<!--- * (Specify the test items included in the plan. Supply references to the following item documentation:
* Requirements specification,
* Design specification,
* Users guide,
* Operations guide,
* Installation guide,
* Features (availability, response time),
* Defect removal procedures, and
* Verification and validation plans.) --->

## 2.1 Program Modules  
<!--- Each developer is responsible for a number of [packages](https://github.com/Tayham/FreeCol/wiki/Packages-Per-Member). The developers will examine the packages and determine whether or not testing and code quality improvement is viable.  Developers will solely generate test cases for the modules package due to its high importance. --->
* net.sf.freecol
  * Analyzed Cyclomatic Complexity for sub-packages
  * Analyzed Reference Amounts for sub-packages
  * Standardized the format of the code base for consistency
  * Utilized tools to detect bugs and other abnormalities in the code base
* src.net.sf.freecool.common.model
  * Extracted methods to reduce Cyclomatic Complexity (where applicable)
  * Generated test cases for the necessary classes
 
		
## 2.2 User Procedures 
After a modification on the code base has been performed the person who modified the code (modifier) will then build and launch the application ensuring that the applications builds properly and functions properly. The modifier will then update the [Class Refactoring Form](https://docs.google.com/spreadsheets/d/1YKwRu6nWQ_7-jexYQNglseNkphzC0GdxvQHSiRqY2zw/edit?usp=sharing) and add comments where necessary. If the modification contributes towards an issue the modifier will also ensure that the commit will be formatted properly so it can be linked to said issue.

# 3. Features To Be Tested
After using tools to determine which modules would be best fit for testing, our group decided to test src.net.sf.freecool.common.model due to its the amount of dependees it is responsible for.
	

# 4. Features Not To Be Tested
* Server / Multiplayer Features - were not tested due to lack of necessary resources to test a multiplayer environment
* Main Menu - was not tested due to not being referenced enough to be prioritized in testing
* Lower Level Functions i.e. sound, animations, and resources - were not tested due to the added complexity of writing tests for these functions (having to mock objects) being determined to not be worth the extra effort
		
# 5. Approach
(Describe the overall approaches to testing. The approach should be described in sufficient detail to permit identification of the major testing tasks and estimation of the time required to do each task. Identify the types of testing to be performed along with the methods and criteria to be used in performing test activities. Describe the specific methods and procedures for each type of testing. Define the detailed criteria for evaluating the test results.)
(For each level of testing there should be a test plan and the appropriate set of deliverables. Identify the inputs required for each type of test. Specify the source of the input. Also, identify the outputs from each type of testing and specify the purpose and format for each test output. Specify the minimum degree of comprehensiveness desired. Identify the techniques that will be used to judge the comprehensiveness of the testing effort. Specify any additional completion criteria (e.g., error frequency). The techniques to be used to trace requirements should also be specified.)

## 5.1 Component Testing 
(Testing conducted to verify the implementation of the design for one software element (e.g., unit, module) or a collection of software elements. Sometimes called unit testing. The purpose of component testing is to ensure that the program logic is complete and correct and ensuring that the component works as designed.)
 
## 5.2 Integration Testing 
(Testing conducted in which software elements, hardware elements, or both are combined and tested until the entire system has been integrated. The purpose of integration testing is to ensure that design objectives are met and ensures that the software, as a complete entity, complies with operational requirements. Integration testing is also called System Testing.)	 

## 5.3 Interface Testing 
(Testing done to ensure that the application operates efficiently and effectively outside the application boundary with all interface systems.)
	
## 5.4 Security Testing
(Testing done to ensure that the application systems control and auditability features of the application are functional.)

## 5.5 Performance Testing
(Testing done to ensure that that the application performs to customer expectations (response time, availability, portability, and scalability)).

## 5.6 Regression Testing
(Testing done to ensure that that applied changes to the application have not adversely affected previously tested functionality.)

## 5.7 Acceptance Testing
(Testing conducted to determine whether or not a system satisfies the acceptance criteria and to enable the customer to determine whether or not to accept the system. Acceptance testing ensures that customer requirements' objectives are met and that all components are correctly included in a customer package.)

## 5.8 Beta Testing
(Testing, done by the customer, using a pre-release version of the product to verify and validate that the system meets business functional requirements. The purpose of beta testing is to detect application faults, failures, and defects.)
		

# 6.  Pass / Fail Criteria
(Specify the criteria to be used to determine whether each item has passed or failed testing.)

## 6.1 Suspension Criteria
(Specify the criteria used to suspend all or a portion of the testing activity on test items associated with the plan.)

## 6.2 Resumption Criteria
(Specify the conditions that need to be met to resume testing activities after suspension. Specify the test items that must be repeated when testing is resumed.)

## 6.3 Approval Criteria
(Specify the conditions that need to be met to approve test results. Define the formal testing approval process.)

# 7. Testing Process
(Identify the methods and criteria used in performing test activities. Define the specific methods and procedures for each type of test. Define the detailed criteria for evaluating test results.) 

## 7.1 Test Deliverables
(Identify the deliverable documents from the test process. Test input and output data should be identified as deliverables. Testing report logs, test incident reports, test summary reports, and metrics' reports must be considered testing deliverables.)

## 7.2 Testing Tasks
(Identify the set of tasks necessary to prepare for and perform testing activities. Identify all intertask dependencies and any specific skills required.)

## 7.3 Responsibilities
(Identify the groups responsible for managing, designing, preparing, executing, witnessing, checking, and resolving test activities. These groups may include the developers, testers, operations staff, technical support staff, data administration staff, and the user staff.)

## 7.4 Resources
(Identify the resources allocated for the performance of testing tasks. Identify the organizational elements or individuals responsible for performing testing activities. Assign specific responsibilities. Specify resources by category. If automated tools are to be used in testing, specify the source of the tools, availability, and the usage requirements.)

## 7.5 Schedule
(Identify the high level schedule for each testing task. Establish specific milestones for initiating and completing each type of test activity, for the development of a comprehensive plan, for the receipt of each test input, and for the delivery of test output. Estimate the time required to do each test activity.)
(When planning and scheduling testing activities, it must be recognized that the testing process is iterative based on the testing task dependencies.)

# 8. Environmental Requirements

## 8.1 Hardware  
PC or Mac  
Processor speed: 1.5 Ghz or faster  
Memory:	1 GB or more  
Free disk space: 1 GB or more  

## 8.2 Software
Eclipse IDE (Oxygen)  
Java 8 or above  
JUnit 4  
ANT  

## 8.3 Security
N/A  

## 8.4 Tools
See [Additional Tools Used Per Person](https://github.com/Tayham/FreeCol/wiki/Additional-Tools-Used-Per-Person) and [Global Tools Used](https://github.com/Tayham/FreeCol/wiki/Global-Tools-Used)  

## 8.5 Risks and Assumptions
Time Constraints: Only 8 weeks to work on testing  
Other Constraints: Didn't write the software so we don't understand all of the code.  
Risks: Could break software  

# 9. Change Management Procedures
Each group member utilized two additional refactoring tools inorder to increase the quality of code. Using these tools allowed for more efficient debugging and refactoring. 