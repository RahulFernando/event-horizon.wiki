| Use Case      | View and Update Event |
| :------------- | :---------------- |
| Actors | Event Organizer
| Description | This use case describes the process of viewing and updating event details |
| Preconditions | The user is authenticated and logged into the system.
|               | Event status should be draft.
| Main Flows | 1. The user select an event from the event list.
|             | 2. The system redirect user to the event detail page.
|             | 3. The user will do modification to the details.
|             | 4. The user submit the modified event details.
|             | 5. The system validate details and save details.
| Alternative Flows | - If any required fields are empty or contains invalid data, the system prompts user to correct the errors
|             | - If there are technical issues during update (e.g. network failure, server err) the system prompts an error message and ask user to try again.
| Post-conditions | - System display update event.
| Exceptions | 