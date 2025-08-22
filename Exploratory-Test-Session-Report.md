**Session Report**  
Inspired by Jon Bach’s article on Session-Based Test Management (2001)

| Starting Date and time | Tester’s Name | Module |
| :---- | :---- | :---- |
| **August 22, 2025 8:50 AM** | Lucas Dias | “Reschedule Reviews Manually” section of API |

**Test Charter:**  
*Explore* the US05 Reschedule Reviews Manually feature  
*With* Heuristics based on data types, such as invalid dates, and differing date formats.  
*To Discover* whether the software deals well with 

**Session Length:**  
15 minutes

**Notes\*:**

* (I) I was able to add a nonexistent date to the review schedule (August 00\)  
* (I) I was able to add a non-date string to the review schedule (“NEWDATE”)  
* (R) I was able to add a date in a different format (2025/10/01), which then broke the ability to send any further request to fix the specific review date

*(\*) (I)nformation or (R)isks..*

**Defects:**

1. https://github.com/DiasLuc/M2.0-Final-Project-API/issues/3  
2. https://github.com/DiasLuc/M2.0-Final-Project-API/issues/4  
3. https://github.com/DiasLuc/M2.0-Final-Project-API/issues/5

**Questions:**

1. Should it let me reschedule to a date in the past?  
2. Should it let me reschedule to a date that is before another scheduledDate  
3. Should it let me reschedule to a date that is before another actualCompletionDate?  
4. Should it let me reschedule to a date before the originally scheduled date?