| Use Case      | Create Event |
| :------------- | :---------------- |
| Actors | Event Organizer
| Description | This use case describes the process of creating new event|
| Preconditions | The user is authenticated and logged into the system.
| Main Flows | 1. The user click new event button
|            | 2. System redirect user to event create page.
|             | 3. Use then enter the event details 
|             | *a. Event Name* |
|             | *b. Date & Time* |
|             | *c. Location* |
|             | *d. Description* |
|             | 4. User click next button.
|             | 5. System redirect user to gig list page.
|             | 6. User search gigs or vendor by applying filters.
|             | 7. Add one or more vendors to the event.
|             | 8. User submit the event.
| Alternative Flows | - If details are not finalized, user can save event as the draft.
| Post-conditions | - Created event will be listed in the events page.
| Exceptions | - If the entered details are incorrect, system notifies the user.