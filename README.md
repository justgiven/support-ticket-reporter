# Support Ticket Reporter

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![CSV](https://img.shields.io/badge/Data-CSV-217346)
![Status](https://img.shields.io/badge/Status-Planning-lightgrey)

When a support team starts its shift, it needs to know which tickets are still open and which customers are waiting for a follow-up. I'm building a Python tool that reads a ticket spreadsheet exported as a CSV file and produces a short report for the team.

## Built with

- **Python**: reads the CSV file and builds the report
- **CSV**: the input format, a ticket spreadsheet exported from a support system

## Planned features

The report will answer three questions:

- How many tickets are open?
- How many tickets fall into each category?
- Which open tickets have a follow-up date earlier than today?

## How it will work

I'll use ten fictional tickets as sample data. Each ticket will have an ID, a category, a status and a follow-up date. The tool will read the file, count and group the tickets, and print the report.

## Project status

The project scope is defined. The next step is to create the sample CSV and write the first Python feature to count open tickets.

## Future improvements

To be added once the first version works.

## Getting started

There is no code to run yet. Setup instructions will be added with the first working feature.
