
# Test Case: TC-LOGIN-002

## Test Case Title
Verify that login is rejected when an incorrect password is supplied.

## Application Under Test
Practice Test Automation – Public Login Demo

## Test Type
Functional Testing – Negative Testing

## Priority
High

## Preconditions
1. Login page is accessible.
2. User knows the valid demo username.
3. Browser is available.

## Test Data
Username: student
Password: incorrectPassword

## Test Steps

| Step | Action | Expected Result |
|---|---|---|
| 1 | Open the login page | Login page loads |
| 2 | Enter valid username | Username is accepted |
| 3 | Enter incorrect password | Password is entered and masked |
| 4 | Click Submit | Login attempt is processed |
| 5 | Observe the response | Error message is displayed |
| 6 | Read the error message | "Your password is invalid!" is displayed |

## evidence
evidence/TC-LOGIN-002-invalid-password-chrome.png
