This section include use cases related to normal user.

1. User registration

| Use Case      | User Registration |
| :------------- | :---------------- |
| Actors | Normal User, Vendor
| Description | This use case describes the process of registering new user into the system, distinguishing between normal users and vendors.|
| Preconditions | The user access the registration page 
| Main Flows | 1. The user selects the desired registration type: 
|             | *a. Normal* |
|             | *b. Vendor* |
|             | 2. The use choose the registration method: 
|             | *a. Email/Password* |
|             | *b. Google Account* |
|             | 3. If the registration via Email/Password: 
|             | *a. The user provides email and password.*
|             | *b. The system then validate email and password.*
|             | *c. The user submit the registration form.*
|             | 4. If the registration via Google Account:
|             | *a. The user selects google icon.*
|             | *b. The system redirect to Google's authentication page.*
|             | *c. The user authenticates via Google and grant permission.*
|             | *d. The system retrieves basic information from Google.*
|             | *e. For vendors only: The user is prompted to provide additional details:* 
|             | *i. Full Name*
|             | *ii. Location*
|             | *iii. Phone Number*
|             | *iv. Skills*
| Alternative Flows | - If any required are fields are empty or contains invalid data, the system prompts user to correct the errors
|             | - If there are technical issues during registration (e.g. network failure, server err) the system prompts an error message and ask user to try again.
| Post-conditions | - For normal users: The account is successfully created, granting access to basic system features.
|                 | - For vendors: The vendor account is successfully created, granting access to advanced system features.
| Exceptions | - If the registration process is interrupted or canceled by the user, the system returns to the registration page without creating an account.

2. User authentication

| Use Case | User Authentication |
| :------- | :------------------ |
| Actors   | Registered User
| Description | This use case describes the process of user authentication 
| Precondition | - The user is registered in the system
|              | - The user access the login page
| Main Flow    | 1. The user navigate to user login page
|              | 2. The user select preferred authentication method
|              | *a. Email/Password*
|              | *b. Google Account*
|              | 3. If authentication via Email/Password:
|              | *a. The user provide email and password used in registration process.*
|              | *b. The system verifies entered credentials against the stored data.*
|              | 4. If authenticate via Google account:
|              | *a. User selects Google account option.*
|              | *b. The system redirects to Google's authentication page.*
|              | *c. The user authenticates via Google and grants necessary permissions.*
|              | *d. The system retrieves the user's basic information from Google.*
|              | *c. The system verifies if the Google account email is associated with a registered user in the system.*
| Alternative Flows | - If the user forgets their password, they can request a password reset lint via email 
|              | - If there are technical issues during authentication (e.g., network failure, server errors), the system displays an appropriate error message and advises the user to try again later.
| Post-conditions | - If authentication is successful, the user gains access to the system's protected resources and features.
|              | - If authentication fails, the user remains on the login page with appropriate error messages displayed.
| Exceptions   | - If the user account is inactive or suspended, the system prevents authentication and notifies the user accordingly.
|              | - If the credentials are invalid, the system prevent authentication and provide re-enter credentials.

3. User profile details view and update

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

4. View and search gigs posted by vendors

| Use Case | View and Search Gigs Posted by Vendors |
| :------- | :------------------------------------- |
| Actors   | User, Vendor |
| Description | This use case outlines the process for users to view and search gigs (services) posted by vendors within the system. Users can browse available gigs and search for specific ones based on criteria such as keywords, category, or location.
| Preconditions | - The user is logged into the system.
|               | - The user navigates to the home page or all gigs page.
| Main Flow | 1. The user accesses the gigs page from the navigation menu.
|           | 2. The user is presented with a list of available gigs posted by vendors.
|           | 3. The user browses through the list of gigs.
|           | 4. If the user wants to search for specific gigs:
|           | *a. The user enters keywords, selects categories, or specifies location filters in the search bar.*
|           | *b. The system filters the list of gigs based on the provided search criteria.*
|           | 5. The user selects a gig from the filtered or unfiltered list to view its details.
|           | 6. The system displays detailed information about the selected gig
|           | 7. The user can interact with the gig:
|           | *a. Save the gig for later reference.
| Alternate Flows | - If there are no gigs available or matching the user's search criteria, the system displays a message indicating no results found.
|           | - If there are technical issues retrieving gig data (e.g., server errors, database connection problems), the system displays an appropriate error message and advises the user to try again later.
| Post-conditions | - The user can view detailed information about gigs posted by vendors and interact with them as desired.
| Exceptions |  |
