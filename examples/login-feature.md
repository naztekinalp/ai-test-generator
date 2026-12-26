# Example: Login Feature with Lockout

## Input
Feature: User Login
Description: Users can log in with email and password. Account locks after 5 consecutive failed attempts.
Acceptance Criteria:
- Valid credentials → dashboard
- Invalid credentials → error message
- Account locked after 5 failed attempts for 15 minutes
- Locked account shows clear message

## Detailed Generated Gherkin

```gherkin
Feature: User Login with Account Lockout

  Background:
    Given a registered user with email "user@example.com" and password "SecurePass123!"

  @happy-path @p0
  Scenario: Successful login with valid credentials
    When the user enters "user@example.com" and "SecurePass123!"
    And clicks the Login button
    Then the user should be redirected to the dashboard
    And a valid session cookie should be set

  @negative @p0
  Scenario: Login with invalid password
    When the user enters "user@example.com" and "WrongPassword"
    And clicks the Login button
    Then an error message "Invalid email or password" should be displayed
    And the user should remain on the login page
    And the failed attempt counter should increment

  @lockout @p0 @critical
  Scenario: Account lockout after 5 failed attempts
    Given the user has failed login 4 times already
    When the user enters an incorrect password again
    Then the account should be locked
    And the message "Account locked for 15 minutes due to too many failed attempts" should appear
    And further login attempts should be blocked until the lockout expires

  @recovery @p1
  Scenario: Successful login after lockout period expires
    Given the account was locked 16 minutes ago
    When the user enters valid credentials
    Then the login should succeed
    And the failed attempt counter should be reset

  @security @p1
  Scenario: Brute force protection rate limiting
    When more than 10 login attempts are made from the same IP within 1 minute
    Then the system should temporarily block the IP
    And return a rate limit response
```

### Risks Identified
- Brute force attacks
- Session fixation
- Account enumeration via error messages
- Timing attacks on lockout
