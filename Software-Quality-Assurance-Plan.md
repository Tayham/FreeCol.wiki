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
## 5.1 Component Testing 
Previously implemented test cases all passed prior to and after our refactorings/additions. Tests can be run using `ant testall`.
 
## 5.2 Integration Testing 
Tests have been conducted and passed on multiple hardware devices as well as on both the Windows 10 and MacOS High Sierra operating systems.	 

## 5.3 Interface Testing 
Interface testing has been done on numerous monitors, screen sizes, and resolutions to ensure game playback has not been hindered. 
	
## 5.4 Security Testing
Since game plays offline, security testing has not been conducted. 

## 5.5 Performance Testing
After making our changes, we played the game for a few sessions in order to ensure smooth gameplay.  

## 5.6 Regression Testing
Existing unit tests were ran and all passed after our refactorings were made. All previous functionality seems stable.

## 5.7 Acceptance Testing
After making our changes, we played the game and everything ran properly. 

## 5.8 Beta Testing
We selected a random person to play our game and check for any bugs or faults.  
		

# 6.  Pass / Fail Criteria
An element has passed testing if the same test succeeds after the change has been implemented. This can be accomplished through regression testing.
  
## 6.1 Suspension Criteria
When Running JArchitect we found that the model package accounted for a lot of core functionality. From then we decided to suspend testing on other elements and to focus solely on src.net.sf.freecool.common.model.

## 6.2 Resumption Criteria
After fully testing the model package, we may resume testing on other components once all test cases pass. 

## 6.3 Approval Criteria
In order for test approval, all test cases must pass and the game should function as normal. 

# 7. Testing Process 
Additional Test Cases can be found in the tests/towson folder and are incorporated into the build  
Code has been extensively refactored using a variety of tools including SonarLint, AutoRefactor, CodePro, manual extraction, and many others..  
Implemented JavaDocs, Testing Reports, and JArchitect visualizations of complexity which are all located in their corresponding folders in the build directory.  
Adding a cool feature that lets you build mountains anywhere. Who doesn't like an unfair tactical advantage?  

## 7.1 Test Deliverables
Test case results can be found in build/report/index.html. The refactored and newly featured program can be executed via FreeColRefactored.jar.

## 7.2 Testing Tasks
In order to prepare and perform the testing activities, we had to install the majority of our plugins and tools via the eclipse marketplace. Other software such as JArchitect and Randoop had to be installed and ran outside of eclipse's scope. 

## 7.3 Responsibilities
Each group member was responsible for using two tools in order to improve the overall quality of the software. These tools would be used on the packages they are [assigned](https://github.com/Tayham/FreeCol/wiki/Packages-Per-Member). We used a spreadsheet to track each individual's progress on their package wwhich can be found [here](https://docs.google.com/spreadsheets/d/1YKwRu6nWQ_7-jexYQNglseNkphzC0GdxvQHSiRqY2zw/edit?usp=sharing).

## 7.4 Resources
Each group members packages which they are responsible for are located in [Packages Per Member](https://github.com/Tayham/FreeCol/wiki/Packages-Per-Member) and tools used by each member can be found [here](https://github.com/Tayham/FreeCol/wiki/Additional-Tools-Used-Per-Person).

## 7.5 Schedule
Weeks 1-3: Determine package dependencies and conduct refactorings
Weeks 4-6: Continue refactoring and implement test cases
Weeks 7-8: Implement new feature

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