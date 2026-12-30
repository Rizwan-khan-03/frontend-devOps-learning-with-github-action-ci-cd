Final Concept:

jobs → Multiple jobs define karta hai.
steps → Ek job ke andar sequentially execute hote hain.
needs → Multiple jobs ke beech execution order control karta hai.
runs-on → Job ke execution environment ko define karta hai.

Yaad rakho: GitHub Actions mein jobs default parallel ho sakte hain, lekin ek job ke steps sequentially execute hote hain. needs use karke hum jobs ko bhi sequential bana sakte hain.


for this file  conditional
.github/workflows/conditional-workflow.yml

Step	Expected Result
Step 1 - Success	                 ✅ Success
Step 2 - Failure Test	             ❌ Failed
Step 3 - Success Condition	         ⏭️ Skipped
Step 4 - Failure Condition           ✅ Executed
Step 5 - Always Condition	         ✅ Executed
Step 6 - Cancelled Condition	     ⏭️ Skipped

6. Real-World DevOps Example

Maan lo tumhare Node.js application mein:

Dependencies install karni hain.
Tests execute karne hain.
Test failure hone par notification deni hai.
Test reports collect karni hain.

Example:
name: Node CI

on:
  push:
    branches:
      - develop

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test -- --watch=false

      - name: Failure Message
        if: failure()
        run: echo "Tests failed. Please check logs."

      - name: Final Status Message
        if: always()
        run: echo "CI execution completed or stopped."
