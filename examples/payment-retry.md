# Example: Payment Retry Feature

## Input
Users can retry a failed payment. System must prevent duplicate charges.

## Generated Scenarios

### P0 — Critical
- Successful retry after temporary failure
- No duplicate charge on concurrent retries
- Idempotency key enforced

### Gherkin
```gherkin
Scenario: Concurrent retries do not create duplicate charges
  Given a payment that failed
  When two retry requests are sent at the same time
  Then only one charge should be created
  And the second request should return the existing result
```

### Automation
`@e2e @payments @critical`
