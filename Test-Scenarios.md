### [Test Cases](https://docs.google.com/document/d/1VAByhIN_d9IRqsd7lHAkfh9jvTPkv3i4gdU1pZMMX2g/edit?usp=sharing)
## API Endpoints
- User request `/accidents/{year}` endpoint.
  - **[API_DATA_1]** Returns valid data when called for a valid year.
  - **[API_DATA_2]** Returns an error/invalid message when called invalid year (below 2012 or above 2025).
- User request `/accidents/{year}/summary` endpoint.
  - **[API_DATA_3]** Returns a valid summary of the accident that year when called for a valid year.
  - **[API_DATA_4]** Returns an error/invalid message when called with an invalid year.
- User request `/predict/accident` endpoint.
  - **[API_PREDICT_1]** Returns prediction of accident occurrence with valid attributes.
- User request `/predict/injuries` endpoint.
  - **[API_PREDICT_2]** Returns prediction of accident occurrence with valid attributes.

## Frontend Components
### Home page
- **[UI_APP_1]** Verify that the user can navigate through pages.
### Dashboard page
- **[UI_DASHBOARD_1]** Verify that the user can navigate and see the dataframe inside the data tab and the data changes when the user changes the year.
- **[UI_DASHBOARD_2]** Verify that the user can navigate and see the graph tab and select different attributes for the bar graph.
- **[UI_DASHBOARD_3]** Verify that the user can navigate to the map tab and choose between 2D and 3D map.
- **[UI_DASHBOARD_4]** Verify that the summary tab appears.
