| Use Case      | View and Update Event |
| :------------- | :---------------- |
| Actors | Event Organizer
| Description | This use case describes the process of viewing and updating event details |
| Preconditions | The user is authenticated and logged into the system.
|               | Event status should be draft.
| Main Flows | 1. The user select an event from the event list.
|             | 2. System redirect user to the event detail page.
|             | 3. User will do modification to the details.
|             | 4. User submit the modified event details.
|             | 5. System validate details and save updated details.
| Alternative Flows | - If any required fields are empty or contains invalid data, the system prompts user to correct the errors
|             | - If there are technical issues during registration (e.g. network failure, server err) the system prompts an error message and ask user to try again.
| Post-conditions | - System display update event.
| Exceptions | 