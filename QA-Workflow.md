# Index

* [Introduction](#Introduction)
* [Software](#Software)
* [Check List](#Check-List)
* [QA Workflow](#QA-Workflow)
* [Bug Hunting](#Bug-Hunting)
* [QA Stylesheet](#QA-Stylesheet)
* [Quality Testing](#Quality-Testing)

***

# Introduction
For our QA tests, we will use a specific workflow to ensure that our game works as well as possible. We will do a QA test once a week.

# Software
- Trello
- Github Issues

# Check List
Before getting into the workflow, we will start always doing a checklist of how things should work and what elements should appear, etc. We will do this to ensure that none of the QA members forget or overlook a basic mechanic or element.

# QA Workflow
We wanted a process that followed the following guidelines:
 1. Planning
 2. Analysis and design
 3. Implementation and Execution 
 4. Reporting. So in conclusion we decided that the QA Workflow process will look as follows: 

![QA Workflow](https://user-images.githubusercontent.com/46872250/111066244-3901bd00-84be-11eb-9f81-196d43b1e579.png)

- Incoming issues & feedback: Here we will list all the issues found by the QA when testing and all the problems that our users have found.
- Additional functionality: Here we will list all the features that are not issues nor feedback but features necessary for our sprints that have not been tested yet. This way we can see if they work well or they have issues.
- To Do: Issues or features that are being tested at the moment.
- Developers review: Issues and features being fixed by developers.
- Checking: Features and issues that have been fixed by developers and that at the moment QA members are re-testing.
- Verification: In this process, our Lead will do a final check so that everything works as expected.

# Bug Hunting
We will find bugs and problems in multiple ways. The first one and more common will be by GitHub issues. In there, our users and players will post the issues they encounter during the playtesting sessions and once the gold is released. Next, we will be checking through the whole process for bugs and problems. Those will be listed internally in the Trello checklist. Finally, the last way to find bugs will be by checking that all functions needed for the sprints work correctly. Every sprint we will check the needed functionalities and milestones and if any of them doesn't work as expected we will put them into the issues section of our QA Workflow.

# QA Stylesheet
Our bug reports will follow the GitHub issue format where we will include a short description of the problem, the steps required to reproduce it if possible, and the bug severity. Any additional information such as possible solutions or ideas or more detailed descriptions will be encouraged but not necessary since it is not always available.
The severity needs to follow the following style:
| Image| Color hex | Text | Use Case |
| :---: | :---: | :---: | :---: |
|![bug](https://user-images.githubusercontent.com/46872250/111066493-acf09500-84bf-11eb-9c26-663edd576286.png) | #D73A4A | Bug | Report a bug. |
|![image](https://user-images.githubusercontent.com/46872250/111066609-2c7e6400-84c0-11eb-9f64-77bd41b95c6d.png)| #0075CA| Documentation | Label a documentation error, typo or similar. |
|![image](https://user-images.githubusercontent.com/46872250/111066782-17560500-84c1-11eb-8cfc-649fe51d7275.png)| #CFD3D7 | Duplicate | Mark the issue as duplicated issue. (Recommended to link the first related issue) |
|![image](https://user-images.githubusercontent.com/46872250/111066692-a7e01580-84c0-11eb-9d11-1f719d4eae82.png) | #A2EEEF | Enhancement | Label as an enhancement suggestion. |
|![image](https://user-images.githubusercontent.com/46872250/111066748-ed044780-84c0-11eb-853a-97f6efcc3d51.png) | #7057FF | Good first issue | Mark as first issue. |
|![image](https://user-images.githubusercontent.com/46872250/111066824-4ff5de80-84c1-11eb-8e10-79dea5e6312a.png) | #008672 | Help wanted | Ask for help |
|![image](https://user-images.githubusercontent.com/46872250/111066937-e9bd8b80-84c1-11eb-9c97-239c2ae1f53c.png) | #E4E669 | Invalid | Invalid issue. |
|![image](https://user-images.githubusercontent.com/46872250/111066981-238e9200-84c2-11eb-99c5-427f880b43c3.png) | #D876E3 | Question | Mark issue as a question instead of a problem or bug. |
|![image](https://user-images.githubusercontent.com/46872250/111067004-41f48d80-84c2-11eb-978e-de8305cd4c36.png) | #FFFFFF | Wontfix | Label the issue as not planned to fix.|

# Quality Testing
Most of the issues will be found via playtesting. We will do two types of playtesting: the first one internally with our QA testers and the second one with playtesters and real users. We will do playtesting and usability and heuristic evaluations.
