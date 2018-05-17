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
## 1.1 Objectives 
The objectives of the testing activites being conducted are to use quantitative, technical and practical testing methods and tools to improve the overall quality of this large scale project and to test some of the components in order to ensure proper functionality. Deliverables include higher quality code through refactoring, improved testing, and documentation, as well as a novel new feature implemented into the software. 

## 1.2 Testing Strategy 
See [Test Plan Steps](https://github.com/Tayham/FreeCol/wiki/Test-Plan---Steps)

## 1.3 Scope 

Due to the large size and complexity of the code base, our team determined that we should divide the packages between us equally (See [Packages Per Member](https://github.com/Tayham/FreeCol/wiki/Packages-Per-Member)). Each member would then investigate their respective packages to determine whether their packages should be contained within the scope of testing. Once this process was concluded, we determined to limit our scope to mainly the models package due to the high cyclomatic complexity and the high amount of overall references throughout the project.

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
  * Analyzed cyclomatic complexity for sub-packages
  * Analyzed reference amounts for sub-packages
  * Standardized the format of the code base for consistency
  * Utilized tools to detect bugs and other abnormalities in the code base
  * Generate documentation through JavaDocs, Readmes, and Testing Reports
* src.net.sf.freecool.common.model
  * Extracted methods to reduce cyclomatic complexity (where applicable)
  * Generated test cases and test reports for all testable classes
 
		
## 2.2 User Procedures 
After a modification on the codebase has been performed, the person who modified the code (modifier) will then build and launch the application ensuring that the applications builds properly and functions properly. The modifier will also run all existing test cases ensuring that changes did not affect functionality. The modifier will then update the [Class Refactoring Form](https://docs.google.com/spreadsheets/d/1YKwRu6nWQ_7-jexYQNglseNkphzC0GdxvQHSiRqY2zw/edit?usp=sharing) and add comments where necessary. If the modification contributes towards an issue the modifier will also ensure that the commit will be formatted properly so it can be linked to the corresponding issue through GitHub's issue tracker.

# 3. Features To Be Tested
All packages and interior classes will be refactored if deemed necessary by the modifier. In regards to testing, we determined the scope of our testing and which modules would be best fit for improvement after using tools like CodePro Audit and JArchitect. We have decided to focus testing efforts on the package src.net.sf.freecool.common.model due to its the amount of dependendencies the package has in total and the higher cyclomatic complexity of the interior methods of classes within.
	

# 4. Features Not To Be Tested
* Server / Multiplayer Features - were not tested due to lack of necessary resources to test a multiplayer environment as well as it not fitting our overall use case for the program.
* Main Menu - was not tested due to not being referenced enough to be prioritized in our timeline for testing.
* Lower Level Functions i.e. sound, animations, and resources - were not tested due to the added complexity of writing tests for these functions (having to mock objects) being determined to not be worth the extra effort within our time constraints.
		
# 5. Approach
## 5.1 Component Testing 
Previously implemented test cases all passed prior to and after our refactorings/additions. Tests can be run using `ant testall`. We carried out most testing as individual unit testing.
 
## 5.2 Integration Testing 
Tests have been conducted and passed on multiple hardware devices as well as on both the Windows 10 and MacOS High Sierra operating systems. Integration between classes has been tested through Randoop generated error tests.	 

## 5.3 Interface Testing 
Interface testing has been done on numerous monitors, screen sizes, and resolutions to ensure game playback has not been hindered. Usability has been ignored.
	
## 5.4 Security Testing
Since game plays offline, security testing has not been conducted. Other security concerns were not made prevalent during our time with the project.

## 5.5 Performance Testing
After making our changes, we played the game for a few sessions in order to ensure smooth gameplay.  

## 5.6 Regression Testing
Existing unit tests were ran and all passed after our refactorings were made. Regression tests have also been generated periodically through Randoop, a command line tool that randomly creates regression tests in a set interval. Some errors with this test generation tool prevented direct integration with the build process. All previous functionality seems stable and tested for.

## 5.7 Acceptance Testing
After making our changes, we played the game and everything ran properly. The final acceptance of the product is not a feasible goal due to the open source nature of the platform.

## 5.8 Beta Testing
We selected a random person to play the game and check for any bugs or faults. We similarly have played the game for longer than maybe we should have during our time constraints and discovered no debilitating faults.
		

# 6.  Pass / Fail Criteria
An element has passed testing if the JUnit unit tests written manually and generated by CodePro pass. Another metric for passing is whether the same test succeeds after the change has been implemented. This can be accomplished through regression testing generated through Randoop and other tools used.
  
## 6.1 Suspension Criteria
During and after refactoring all packages within the project. We attempted to narrow our scope due to time. When Running JArchitect and CodePro Audit, we found that the model package accounted for a lot of core functionality and held the most references. See linked output in the JArchitectOut folder and below. From then we decided to suspend testing on other elements and to focus solely on src.net.sf.freecool.common.model.

![number of references](https://raw.githubusercontent.com/Tayham/FreeCol/master/JArchitectOut/JArchitectReportFiles/package_cyclomatic_complexity.png)

## 6.2 Resumption Criteria
After fully testing the model package, we may resume testing on other components/packages once all test cases pass and program is stable. 

## 6.3 Approval Criteria
In order for test approval, all test cases must pass and the game should function as normal during sustained play. 

# 7. Testing Process 
* Additional Test Cases can be found in the tests/towson folder and are incorporated into the ANT build process  
* Code has been extensively refactored using a variety of tools including SonarLint, AutoRefactor, CodePro, manual extraction, and many others..  
* Implemented JavaDocs, Testing Reports, and JArchitect visualizations of complexity which are all located in their corresponding folders in the build directory.  
* Adding a cool feature that lets you build mountains anywhere. Who doesn't like an unfair tactical advantage?  

## 7.1 Test Deliverables
Test case results can be found in build/report/index.html. The refactored and newly featured program can be executed via FreeCol.jar after running `ant` from the command line which generates the build folder.

## 7.2 Testing Tasks
In order to prepare and perform the testing activities, we had to install the majority of our plugins and tools via the eclipse marketplace. Other software such as JArchitect and Randoop had to be installed and ran outside of Eclipse's scope. 

## 7.3 Responsibilities
Each group member was responsible for using two tools in order to improve the overall quality of the software. These tools would be used on the packages they are [assigned](https://github.com/Tayham/FreeCol/wiki/Packages-Per-Member). We used a spreadsheet to track each individual's progress on their package which can be found [here](https://docs.google.com/spreadsheets/d/1YKwRu6nWQ_7-jexYQNglseNkphzC0GdxvQHSiRqY2zw/edit?usp=sharing).

## 7.4 Resources
Each group member's packages which they are responsible for are located in [Packages Per Member](https://github.com/Tayham/FreeCol/wiki/Packages-Per-Member) and tools used by each member can be found [here](https://github.com/Tayham/FreeCol/wiki/Additional-Tools-Used-Per-Person).

## 7.5 Schedule
Weeks 1-3: Determine package dependencies and conduct refactorings  
Weeks 4-6: Continue refactoring and implement test cases  
Weeks 7-8: Implement new feature and finalize build process  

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
All code has been managed through GitHub which has allowed the recording and management of changes, as well as the tracking of issues. Each group member utilized two additional refactoring tools in order to increase the quality of code further. Using these tools allowed for more efficient debugging and refactoring. Testing should be be done client-side and at build time after the use of these tools to ensure consistent and maintainable software after every change and also for the foreseeable future. We have found that since our initial changes, "debt" has significantly lowered. Debt is defined by JArchitect to be the sum of estimated effort in time to fix all present issues. This is a step in that direction (See below) 
![debt](https://raw.githubusercontent.com/Tayham/FreeCol/master/JArchitectOut/JArchitectReportFiles/Screen%20Shot%202018-05-16%20at%2010.20.31%20PM.png)