# Example: Login Feature

## Input
Feature: User Login
Description: Users can log in with email and password
Acceptance Criteria:
- Valid credentials → dashboard
- Invalid credentials → error message
- Account locked after 5 failed attempts

## Generated Output (sample)
### Risks
- Brute force attacks
- Session fixation

### Scenarios
Given a registered user  
When they enter valid credentials  
Then they are redirected to the dashboard

... (full example in the prompt)
