7. Interview Questions

Q1. What is conditional execution in GitHub Actions?

Conditional execution controls whether a job or step runs based on an expression.

Q2. Difference between job-level and step-level if?

Job-level if controls the entire job, while step-level if controls individual steps.

Q3. What does failure() do?

It evaluates to true when a relevant earlier step or dependency has failed.

Q4. Difference between always() and success()?

always() evaluates to true regardless of prior success or failure, including cancellation.
success() evaluates to true when preceding execution has succeeded.

Q5. Why use if conditions in CI/CD?

To control environment-specific operations, failure handling, notifications and deployment steps.