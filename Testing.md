## 1 Test cases
[Test cases](https://docs.google.com/spreadsheets/d/1qZdclSDuHJm1TBk41TaJ0pP0QbNEF1VTzmTAQJD_b1M/edit#gid=1337405225)


## 2 Testing types
| Type of testing  | Examples Android |
| ------------- | ------------- |
| Unit Test  | > Test small pieces of logic for each use-case with the help of unit testing <br /> > Test localization details  |
| API Test | Input-output tests for API  |
| Integration Test | Testing the interaction of new components with the rest of the system  |
| System Test | Manual testing of the application interface |
| Install/uninstall Testing | testing applications for the possibility of removing the application and the system's response to the installation (appearance of a new user) / removal of the application  |
| Alpha & Betta Testing | testing an app with the help of users |


## 3 Tools
Provide Tools
| Subject  | Tool |
| ------------- | ------------- |
| Android App|  > Kaspresso for localization testing <br /> > kotest for unit testing <br /> > Manual Testing <br /> > lint for codestyle testing |
| API | Postman |
| Frontend | Selenium |
| Backend | Go built-in Unit Tests + self-written e2e tests|



## 4 Report
Report (how to fix, how to find, how to minimize)

Overall plan is as follows:
1. Preplan test cases according to the provided SRS
2. During development, implement as much unit-tests for the provided cases as possible. For example, cases with malformed request data are pretty easy to catch at early stages
3. For test cases that require multiple services being setup, integration and end-to-end tests might be a more viable option. Implement and **automate** those as early as possible to catch bugs during development
4. With system being nearly done, performance and load testing are necessary to provide high SLAs and best possible user experience
5. With results on unit, integration, e2e and load testing, it is time to define metrics that will allow us to interpret the current state of an application (amount of requests, errors, data bandwidth etc.). After the launch of the product, these metrics will help us with diagnosing the system in real-time.

## 5 Conclusion
Conclusion (how to minimize time, bugs,  in next project, based on experience)

Necessary steps to minimize time spent on debugging:
1. Implement basic test cases ahead of development to catch them **asap**
2. Automate the test infrastructure to ease the testing itself, this allows for iterative testing and drastically raises the quality of a developed product
3. Extract **measurable** metrics that will allow you to recognise unwanted behaviours in system. Rely on them during testing.
4. Ideally, each release of the product must be fully tested ahead of time at least in the form of end-to-end tests. Only exception is when a bug could not be properly diagnosed and thus fixed. For such cases, canary deployments might be a good solution
