# Python and Flask practice plan

Three independent coding exercises for backend development. This repository contains project briefs only. The implementations are still to come.

## 1. Expense tracker API

Start with a Flask endpoint that accepts an amount, category and date. Store amounts in paise. Add a monthly total by category.

**Check:** Record two food expenses of 125 and 75 rupees. Confirm a February total of 200 when both dates are in February and 125 after moving the second expense to March. Reject negative amounts.

## 2. Student records

Create a MySQL table with a unique roll number. Practise adding, retrieving, updating and deleting records using parameterised queries and fictional data.

**Check:** Insert a duplicate roll number and verify the original row stays unchanged. Test a lookup for an unknown student.

## 3. Personal task manager

Implement sign-in with a maintained authentication library. Add task creation, completion and filtering by owner.

**Check:** Create two test users. Verify each can edit only their own tasks, including when a request supplies a different task ID.

## How to record progress

For each exercise, include run instructions, a sample request and a test. Document one bug, its cause and the change that fixed it. Mark an exercise complete only after running it locally and explaining the code.
