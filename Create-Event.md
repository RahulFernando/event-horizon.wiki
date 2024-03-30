| Use Case      | Create Event |
| :------------- | :---------------- |
| Actors | Event Organizer
| Description | This use case describes the process of creating new event|
| Preconditions | The user is authenticated and logged into the system.
| Main Flows | 1. The user click new event button
|            | 2. The System redirect user to event create page.
|             | 3. Use then enter the event details 
|             | *a. Event Name* |
|             | *b. Date & Time* |
|             | *c. Location* |
|             | *d. Description* |
|             | 4. The User click next button.
|             | 5. The System redirect user to gig list page.
|             | 6. The User search gigs or vendor by applying filters.
|             | 7. The user add one or more vendors to the event.
|             | 8. User submit the event.
| Alternative Flows | - If the details are not finalized, user can save event as a draft.
| Post-conditions | - Created event will be listed in the events page.
| Exceptions | - If the entered details are incorrect, system notifies the user.