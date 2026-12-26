# Example: Payment Retry Feature

## Input
Users can retry a failed payment. System must prevent duplicate charges using idempotency.

## Detailed Generated Scenarios

### P0 — Critical
- Successful retry after temporary failure
- No duplicate charge on concurrent retries
- Idempotency key enforced

### Full Gherkin

```gherkin
Feature: Payment Retry with Idempotency

  Background:
    Given the user has an order of 149.99 USD ready for payment
    And the payment gateway is configured with idempotency support

  @p0 @idempotency
  Scenario: Successful retry after temporary failure
    Given the first payment attempt fails with a temporary network timeout
    When the user retries the payment
    Then the same idempotency key should be reused
    And the user should be charged exactly once
    And the order should be marked as paid

  @p0 @concurrency
  Scenario: Concurrent retries do not create duplicate charges
    Given a previously failed payment
    When two retry requests with the same idempotency key are processed at the same time
    Then only one charge should be created
    And both requests should receive the same success response

  @p1 @max-retries
  Scenario: Permanent failure is not retried
    Given the gateway returns "card_declined"
    When the system evaluates the error
    Then automatic retry should be skipped
    And the user should be prompted to use another payment method
```

### Automation Suggestion
`@e2e @payments @critical` — Use Playwright with request interception to simulate failures.
