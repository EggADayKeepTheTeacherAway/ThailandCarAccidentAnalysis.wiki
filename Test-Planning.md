# Project test plan
Author: Phiranath Po-Ngern

## Introduction
In this test plan, we are focusing on the usability and functionality of the project, such as API endpoints and frontend UI components.

## Scope of the Test
### In Scope
All the functional tests are in the scope.
- Unit Tests
  - A test for some functions for reading the file or storing the data.
- API Endpoints Tests
  - `/accidents/{year}` Returns a filtered accident data in JSON format.
  - `/accidents/{year}/summary` Returns a summary of the accidents that occurred in each year, containing the filename, year, total accidents, total death, total injuries, and the first and last accidents of that year.
  - `/accidents/predict` Predict the estimated percentage of whether the accident is likely to occur or not. If the accident occurrence rate is more than 50%, the API will also predict the number of injuries.
- Frontend Component Tests
  - Tabs components: To ensure the user can use the tab component.
  - Graph components: To ensure that the graph components are shown.
  - Sidebar component: To ensure user ability to navigate through pages.
### Out Of Scope
All of the Non-functional tests are not in the scope
- Security Testing
- Stress Testing
- etc.