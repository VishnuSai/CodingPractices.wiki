### Tips/Standards

* All SQL queries should be dynamic, query parameters should not be hard coded
* Table names should be generic. They should not include dates,versions
```
Good: database.region_data_A
Bad: database.region_data_2401, database.region_data_feb_01, database.regionData_v1
```

* Macros should not be used in the final production codes
* Column names should be intuitive and should not be too complex or large


