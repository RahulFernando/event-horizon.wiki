| Use Case | User Profile View and Update |
| :------- | :--------------------------- |
| Actors   | Authenticated User |
| Description | This use case describes the process of viewing and updating user profile details. Upon successful authentication, the user can access their profile from the header navigation. The profile page allows the user to view their existing details and update any relevant information.
| Preconditions | - The user is authenticated and logged into the system.
|               | - The user navigates to the profile page.
| Main Flows    | 1. The authenticated user accesses their profile from the header navigation.
|               | 2. The user is presented with their existing profile details
|               | 3. The user chooses to update their profile details.
|               | 4. The user modifies the desired profile information.
|               | 5. The user saves the changes.
|               | 6. The system validates the updated information
| Alternative Flows | - If there are technical issues during the update process (e.g., server errors, database connection problems), the system displays an appropriate error message and advises the user to try again later.
| Exceptions | - If the user's session expires during the profile update process, the system prompts the user to log in again before proceeding.
|            | - If the is not valid, the system prompt a error message.