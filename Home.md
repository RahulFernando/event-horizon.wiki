# Welcome to the Event Horizon

### Use cases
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