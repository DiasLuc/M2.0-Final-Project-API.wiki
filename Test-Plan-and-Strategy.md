**Adapted Test Plan**  
**and Strategy**  
Based on ISO-29119-3. **Leadership in Software Testing Course** by [Júlio de Lima](http://www.juliodelima.com.br)

**1\. Epic and General Estimate of Testing Effort**

API for spaced-review study planner scheduling app feature

**2\. User Stories and Estimate of Testing Effort**

| Code | Description | Effort |
| :---: | :---- | :---: |
| **US01** | As a learner, I want to add a new study topic with optional notes, so that the system can track it and automatically schedule review dates for me | Medium |
| **US02** | As a learner, I want to see all topics scheduled for review on a specific day, so that I know what I need to study today. | Low |
| **US03** | As a learner, I want to mark a scheduled review as completed, so that I can keep track of which reviews I’ve finished and when. | Medium |
| **US04** | As a learner, I want the system to automatically reschedule missed reviews, so that I can get back on track without manually adjusting all future reviews. | High |
| **US05** | As a learner, I want to manually reschedule a review date, so that I can adjust my study plan if I have scheduling conflicts. | High |
| **US06** | As a learner, I want to view the full review schedule for a specific topic, so that I can see all upcoming reviews and which ones I’ve already completed. | Low |

**3\. Test Conditions and Layers**

**US01: Add a Study Topic**

| ID | Condition | Expected Result | Layer |
| :---- | :---- | :---- | ----- |
| **A** | Filled in Topic and Notes | Topic added to list, and scheduled accordingly | API |
| **B** | Filled in Topic, but empty Notes | Topic added to list, and scheduled accordingly | API |
| **C** | Empty Topic, filled in Notes | Error due to missing Topic | API |
| **D** | Empty Topic and Notes | Error due to missing Topic | API |

**US02: View Daily Review Schedule**

| ID | Condition | Expected Result | Layer |
| :---- | :---- | :---- | ----- |
| **A** | Valid date is entered. There are reviews scheduled for the date entered | List of Topics with reviews scheduled for that day are returned, with their scheduled dates | API |
| **B** | Valid date is entered. There are no reviews scheduled for the date entered | System states that there are no reviews scheduled for that date | API |
| **C** | Invalid date is entered | Error due to invalid date | API |

**US03: Mark Review as Completed**

| ID | Condition | Expected Result | Layer |
| :---- | :---- | :---- | ----- |
| **A** | Pass in valid id, date, and completionDate | System stores  the completionDate for the specific review along with the scheduled date | API |
| **B** | Pass in invalid id, date, or completionDate | System throws error | API |

**US04: Handle Missed Reviews**

| ID | Condition | Expected Result | Layer |
| :---- | :---- | :---- | ----- |
| **A** | Valid ID and Date, Review Date has passed, but review not  marked as completed | System reschedules missed review to next available day and reschedules subsequent reviews | API |
| **B** | Valid ID, but Date that doesn’t correspond to a scheduled review | System throws error regarding wrong date | API |

**US05: Reschedule Reviews Manually**

| ID | Condition | Expected Result | Layer |
| :---- | :---- | :---- | ----- |
| **A** | Valid ID, Date, newDate | Schedule date for the review is changed to newDate, and subsequent reviews are rescheduled automatically | API |
| **B** | Invalid ID | System returns error that Topic wasn’t found | API |
| **C** | Invalid Date | System returns error that Review  wasn’t found | API |
| **D** | Invalid newDate | System returns error that newDate is invalid, so review date  wasn’t changed | API |

**US06: View Topic Details**

| ID | Condition | Expected Result | Layer |
| :---- | :---- | :---- | ----- |
| **A** | Valid Topic ID | All the information for the Topic is shown | API |
| **B** | Invalid Topic ID | System return error that Topic wasn’t found. | API |

**4\. Exploratory Test Missions**

Explore the US05 Reschedule Reviews Manually feature with Heuristics based on data types, such as invalid dates, and differing date formats.

**5\. Non-Functional Tests**

| Type | Test | Expected Result |
| :---- | :---- | :---- |
| Performance | Verify the response time for 100 users requesting their review schedule for the day at the same time | 95th percentile within 100ms (p95 \<= 100ms) |

**6\. Test Automation**

| ID | Condition | Expected Result | Layer |
| :---- | :---- | :---- | ----- |
| **US01-A** | Send POST request to /topics with topic name and notes | 201 response, with newly created object with name, notes, and review schedule | API |
| **US01-A** | Send GET request to /topics | 200 response, with an array with all the topics and their review schedules | API |

