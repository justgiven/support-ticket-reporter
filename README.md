# Support Ticket Reporter

When a support team starts its shift, it needs to know which tickets are
still open and which customers are waiting for a follow-up. I’m building
a Python tool that reads a ticket spreadsheet exported as a CSV file
and produces a short report for the team.

## Questions the report will answer

- How many tickets are open?
- How many tickets fall into each category?
- Which open tickets have a follow-up date earlier than today?

## Sample data

I’ll use ten fictional tickets. Each ticket will have an ID, a category,
a status and a follow-up date.

## Project status

The project scope is defined. The next step is to create the sample CSV
and write the first Python feature to count open tickets.
