

| ID | US01-A-01 |  |
| :---- | :---- | ----- |
| **Title** | Validate that new topic is added, and reviews are scheduled, when topic and notes are provided. |  |
| **Priority** | High |  |
| **Traceability** | US01-A |  |
| **Pre-Conditions** | \- API server is running and accessible |  |
|  |  |  |
| **Steps** | **Action** | **Expected Outcomes** |
| Step 1 | Prepare a valid payload with both “name” and “notes” filled | N/A |
| Passo 2 | Send a POST request to /topics with the payload | 201 status code, with the topic, notes, and its review schedule in the response body |
|  |  |  |
| **Post-Conditions** | List of topics has the new topic, along with its notes and review schedule with five review dates using the forgetting curve (+1, \+2, \+3, \+7, \+15 days) |  |

**Gherkin:**  
**Given** I provide a valid topic name and notes,  
**When** I submit it to the system,  
**Then** the system should create the topic and generate five review dates using the forgetting curve (+1, \+2, \+3, \+7, \+15 days)

| ID | US01-B-01 |  |
| :---- | :---- | ----- |
| **Title** | Validate that new topic is added, and reviews are scheduled, when topic is provided without notes. |  |
| **Priority** | High |  |
| **Traceability** | US01-B |  |
| **Pre-Conditions** | \- API server is running and accessible |  |
|  |  |  |
| **Steps** | **Action** | **Expected Outcomes** |
| Step 1 | Prepare a valid payload with a “name” but no “notes” filled | N/A |
| Passo 2 | Send a POST request to /topics with the payload | 201 status code, with the topic and its review schedule in the response body |
|  |  |  |
| **Post-Conditions** | List of topics has the new topic, with no notes, and review schedule with five review dates using the forgetting curve (+1, \+2, \+3, \+7, \+15 days) |  |

**Gherkin:**  
**Given** I provide a valid topic name without notes,  
**When** I submit it to the system,  
**Then** the system should create the topic and generate five review dates using the forgetting curve (+1, \+2, \+3, \+7, \+15 days)

| ID | US01-C-01 |  |
| :---- | :---- | ----- |
| **Title** | Validate that new topic is NOT added when topic is missing, but notes are provided. |  |
| **Priority** | High |  |
| **Traceability** | US01-C |  |
| **Pre-Conditions** | \- API server is running and accessible |  |
|  |  |  |
| **Steps** | **Action** | **Expected Outcomes** |
| Step 1 | Prepare a valid payload with empty “name”, but  “notes” filled | N/A |
| Passo 2 | Send a POST request to /topics with the payload | 400 status code, with an error that topic name is required |
|  |  |  |
| **Post-Conditions** | List of topics remains the same. |  |

**Gherkin:**  
**Given** I provide valid notes but no topic name,  
**When** I submit it to the system,  
**Then** the system should throw an error stating that topic name is required.

| ID | US01-D-01 |  |
| :---- | :---- | ----- |
| **Title** | Validate that new topic is NOT added when topic is missing, but notes are provided. |  |
| **Priority** | High |  |
| **Traceability** | US01-D |  |
| **Pre-Conditions** | \- API server is running and accessible |  |
|  |  |  |
| **Steps** | **Action** | **Expected Outcomes** |
| Step 1 | Prepare a valid payload with empty “name” and  “notes” | N/A |
| Passo 2 | Send a POST request to /topics with the payload | 400 status code, with an error that topic name is required |
|  |  |  |
| **Post-Conditions** | List of topics remains the same. |  |

**Gherkin:**  
**Given** I provide no topic name or notes,  
**When** I submit it to the system,  
**Then** the system should throw an error stating that topic name is required.

| ID | US02-A-01 |  |
| :---- | :---- | ----- |
| **Title** | Validate that a specific day’s review schedule is returned when a valid date is passed into a GET request at /schedule and there are reviews scheduled for that day. |  |
| **Priority** | High |  |
| **Traceability** | US02-A |  |
| **Pre-Conditions** | \- API server is running and accessible \- There are scheduled reviews in the dataset |  |
|  |  |  |
| **Steps** | **Action** | **Expected Outcomes** |
| Step 1 | Prepare a valid parameter with a valid date. | N/A |
| Passo 2 | Send a GET request to /schedule with the parameter | 200 status code, with the list of topics scheduled for the day  in the response body |
|  |  |  |
| **Post-Conditions** | Only the topics with a review scheduled for the specified date are shown in the response body. No changes to the dataset |  |

**Gherkin:**  
**Given** I provide a valid date,  
**When** I submit it to the system,  
**Then** the system should return the topics with reviews scheduled for that day.

| ID | US02-B-01 |  |
| :---- | :---- | ----- |
| **Title** | Validate that an empty list is returned when a valid date is passed into a GET request at /schedule and there are NO reviews scheduled for that day. |  |
| **Priority** | High |  |
| **Traceability** | US02-B |  |
| **Pre-Conditions** | \- API server is running and accessible \- There are scheduled reviews in the dataset |  |
|  |  |  |
| **Steps** | **Action** | **Expected Outcomes** |
| Step 1 | Prepare a valid parameter with a valid date. | N/A |
| Passo 2 | Send a GET request to /schedule with the parameter | 200 status code, with an empty list  in the response body |
|  |  |  |
| **Post-Conditions** | Only an empty list is shown in the response body. No changes to the dataset. |  |

**Gherkin:**  
**Given** I provide a valid date,  
**When** I submit it to the system,  
**Then** the system should return the topics with reviews scheduled for that day.

| ID | US02-C-01 |  |
| :---- | :---- | ----- |
| **Title** | Validate that an error is returned when an invalid date is passed into a GET request at /schedule. |  |
| **Priority** | High |  |
| **Traceability** | US02-C |  |
| **Pre-Conditions** | \- API server is running and accessible \- There are scheduled reviews in the dataset |  |
|  |  |  |
| **Steps** | **Action** | **Expected Outcomes** |
| Step 1 | Prepare a valid parameter with an invalid date. | N/A |
| Passo 2 | Send a GET request to /schedule with the parameter | 400 status code, with an error stating that the date isn’t valid |
|  |  |  |
| **Post-Conditions** | Only an error message in the response body.. No changes to the dataset. |  |

**Gherkin:**  
**Given** I provide an invalid date,  
**When** I submit it to the system,  
**Then** the system should return an error that the date is invalid..

| ID | US03-A-01 |  |
| :---- | :---- | ----- |
| **Title** | Validate that a specific review is correctly marked as completed when a valid id, date , and completionDate are sent in a POST request to /topics/{id}/reviews/{date}/complete. |  |
| **Priority** | High |  |
| **Traceability** | US03-A |  |
| **Pre-Conditions** | \- API server is running and accessible \- There are scheduled reviews in the dataset |  |
|  |  |  |
| **Steps** | **Action** | **Expected Outcomes** |
| Step 1 | Prepare a valid payload with a valid completionDate for valid id and date parameters.. | N/A |
| Passo 2 | Send a POST request to /topics/{id}/reviews/{date}/complete with the payload | 200 status code, with an object in the response body containing the scheduledDate and actualCompletionDate. |
|  |  |  |
| **Post-Conditions** | The object in the response body showing the scheduledDate, and the completionDate stored in actualCompletionDate.The dataset now contains the completionDate for the specific review. |  |

**Gherkin:**  
**Given** I provide a valid completionDate for valid id and date parameters,  
**When** I submit it to the system,  
**Then** the system should set the actualCompletionDate to completionDate

| ID | US03-B-01 |  |
| :---- | :---- | ----- |
| **Title** | Validate that an error is returned when a specific review with a valid id and date, but invalid completionDate, are sent in a POST request to /topics/{id}/reviews/{date}/complete. |  |
| **Priority** | High |  |
| **Traceability** | US03-B |  |
| **Pre-Conditions** | \- API server is running and accessible \- There are scheduled reviews in the dataset |  |
|  |  |  |
| **Steps** | **Action** | **Expected Outcomes** |
| Step 1 | Prepare a valid payload with a valid completionDate for valid id and date parameters.. | N/A |
| Passo 2 | Send a POST request to /topics/{id}/reviews/{date}/complete with the payload | 400 status code, with an error stating that a valid completionDate is required. |
|  |  |  |
| **Post-Conditions** | Only an error message in the response body. The dataset is unchanged. |  |

**Gherkin:**  
**Given** I provide an invalid completionDate for valid id and date parameters,  
**When** I submit it to the system,  
**Then** the system should return an error

| ID | US03-B-02 |  |
| :---- | :---- | ----- |
| **Title** | Validate that an error is returned when a specific review with a valid id and date, but invalid completionDate, are sent in a POST request to /topics/{id}/reviews/{date}/complete. |  |
| **Priority** | High |  |
| **Traceability** | US03-B |  |
| **Pre-Conditions** | \- API server is running and accessible \- There are scheduled reviews in the dataset |  |
|  |  |  |
| **Steps** | **Action** | **Expected Outcomes** |
| Step 1 | Prepare a valid payload with a valid completionDate for valid id and date parameters.. | N/A |
| Passo 2 | Send a POST request to /topics/{id}/reviews/{date}/complete with the payload | 400 status code, with an error stating that a valid completionDate is required. |
|  |  |  |
| **Post-Conditions** | Only an error message in the response body. The dataset is unchanged. |  |

**Gherkin:**  
**Given** I provide an invalid completionDate for valid id and date parameters,  
**When** I submit it to the system,  
**Then** the system should return an error  
