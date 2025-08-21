**1\. Add a Study Topic**

**Description:** Users can enter a new topic they have studied, along with optional details.  
**Behavior:** Once submitted, the system schedules five review dates automatically using the Ebbinghaus forgetting curve (+1, \+2, \+3, \+7, \+15 days after each review). The topic is tracked individually.  
**Inputs:**

* Topic name (required)  
* Notes (optional)  
  **Output:** Topic added to the system with scheduled review dates.

**2\. View Daily Review Schedule**

**Description:** Users can see which topics are scheduled for review on a specific day.  
**Behavior:** When requested, the system returns all topics scheduled for review on the given date, including their review schedule.  
**Inputs:**

* Date (required)  
  **Output:** List of topics with their scheduled review dates for that day.

**3\. Mark Review as Completed**

**Description:** Users can mark a scheduled review as completed.  
**Behavior:** The system stores the actual completion date along with the originally scheduled date.  
**Inputs:**

* Topic identifier (required)  
* Review date (required)  
* Completion date (default: today, optional override)  
  **Output:** Review is marked as completed, with scheduled and actual completion dates recorded.

**4\. Handle Missed Reviews**

**Description:** The system automatically reschedules reviews that were not completed on time.  
**Behavior:**

* The missed review is rescheduled for the next available day.  
* All subsequent reviews for that topic are shifted forward according to the forgetting curve intervals.  
  **Inputs:**  
* Topic identifier (required)  
* Scheduled review date (required)  
  **Output:** Updated schedule for the topic, with shifted review dates.

**5\. Reschedule Reviews Manually**

**Description:** Users can request to change the date of a specific review.  
**Behavior:** The system updates that review date and automatically shifts subsequent reviews using the forgetting curve intervals.  
**Inputs:**

* Topic identifier (required)  
* Review date to reschedule (required)  
* New review date (required)  
  **Output:** Updated schedule for the topic with adjusted review dates.

**6\. View Topic Details**

**Description:** Users can view all scheduled reviews for a specific topic.  
**Behavior:** The system shows each scheduled review date along with its actual completion date (if completed).  
**Inputs:**

* Topic identifier (required)  
  **Output:** List of all scheduled reviews for the topic, showing:  
  * Scheduled date  
  * Actual completion date (if completed)

