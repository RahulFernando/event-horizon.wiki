| Use Case      | Create Event |
| :------------- | :---------------- |
| Actors | Event Organizer
| Description | This use case describes the process of creating new event|
| Preconditions | The user is authenticated and logged into the system.
| Main Flows | 1. The user click new event button
|            | 2. The system redirect user to event create page.
|             | 3. The user enter the event details:
|             | *a. Event Name* |
|             | *b. Date & Time* |
|             | *c. Location* |
|             | *d. Description* |
|             | 4. The user click next button.
|             | 5. The system redirect user to gig list page.
|             | 6. The user search gigs or vendor by applying filters.
|             | 7. The user add one or more vendors to the event.
|             | 8. The user submit the event.
| Alternative Flows | - If the details are not finalized, user can save event as a draft.
| Post-conditions | - Created event will be listed in the events page.
| Exceptions | - If the entered details are incorrect, system notifies the user.