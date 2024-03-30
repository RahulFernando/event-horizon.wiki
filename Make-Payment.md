| Use Case      | Pay Advance Payment |
| :------------- | :---------------- |
| Actors | Event Organizer, Service Provider
| Description | This use case describes the process payment |
| Preconditions | - The user is authenticated and logged into the system.
|               | - The service provider accepted the event.
| Main Flows | 1. The user select service provider selected for the event.
|             | 2. The system redirect user to service provider detail page
|             | 3. The system show pay option.
|             | 4. The user select pay option.
|             | 5. The system redirect user to payment page.
|             | 6. The system shows card option.
|             | 7. The user pay the amount.
| Alternative Flows | - If the card details are not entered, user need to add card details to the system.
|                   | - If user paying a advance payment, remaining payment will be calculated.
| Post-conditions | - Service provider will be notified via a email.
|                 | - Service provider see the payment made in the event detail page.
|                 | - Generate a receipt.
| Exceptions | - If the user try to pay using invalid card details or without card detail, system prompts and error message.