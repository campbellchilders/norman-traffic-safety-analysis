# Data

The data files are not included in this repository because they were provided for the competition. To run the notebook, place these files in your Google Drive folder:

| File | Contents |
|---|---|
| `ACOG FY19.xlsx`, `ACOG FY21.xlsx`, `ACOG FY23.xlsx`, `ACOG FY25.xlsx`, `ACOG FY26.xlsx` | ACOG traffic counts, one file per count year |
| `Traffic_Project_OU_FALL_PROJECT.xlsx` | City of Norman collision records (`Base_Data` sheet) |
| `Code_Book.xlsx` | Code definitions for the collision file |
| `lanes_lookup.csv` | Lane configuration for each one-mile segment |

The count text column differs by year (`Unnamed: 13`, `Unnamed: 16`, `Unnamed: 11`, `LATEST_COUNT`); the notebook's `files` dictionary maps each year to its column.
