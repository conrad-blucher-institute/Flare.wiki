##  CSPEC JSON Specification 


The CSPEC (Chart Specification) JSON provides instructions for Flare to retrieve, process, and format data into a CSV file suitable for visualization using Highcharts. 


## Structure Overview 
The CSPEC consists of four main sections:

Chart Metadata: Defines the chart name and CSPEC version.

Data Requests: Specifies what data should be retrieved, including its source and retrieval parameters.

Post-Processing: Details the transformations and calculations applied to the retrieved data.

CSV Configuration: Defines how the final data is formatted into a CSV file.

## CSPEC Fields 

### Chart Metadata

chart_name: Specifies the name of the chart that will be generated. Example: "Laguna_Madre"

CSPEC_version: Indicates the version of the CSPEC format used. Example: "1.0.0"

### Data Requests 
The data_requests section contains an array of objects, each representing a data request.

Each request includes:

* key: Identifies the type of data retrieval operation. Example values:

* SemaphoreInputs: Used for retrieving observational or forecasted data.

* SemaphoreOutputLatest: Used for retrieving the latest model predictions.

* args: Contains the parameters for data retrieval, such as:

* column_name: Name of the column in the output CSV.

* location: Specifies the geographic location for data collection.

* source: Indicates the data provider (e.g., NOAATANDC, NDFD_EXP).

* series: Defines the data series to fetch (e.g., dWaterTmp, pAirTemp).

* interval: The data sampling interval in seconds.

* range: Specifies the time range for data retrieval (e.g., [-144, 0] for past 144 hours, [0, 120] for future 120 hours).

* model_names: (For SemaphoreOutputLatest) Lists models contributing to a prediction.

Example Data Request:

    "key": "SemaphoreInputs",

    "args": {

        "column_name": "Air Temperature Measurement",

        "location": "SBI",

        "source": "NOAATANDC",

        "series": "dAirTmp",

        "interval": 3600,

     "range": [-144, 0]


### Post-Processing
The post_processing section applies transformations to the retrieved data. Each operation includes:

* key: Defines the type of processing.

* AddMostRecentMeasurement: Merges the most recent measurement with a corresponding prediction.

* LinearInterpolation: Applies interpolation to fill missing values at specified intervals.

* args: Contains parameters for the operation, such as:

* measurement_col_key: Column name for the observed measurement.

* prediction_col_key: Column name for the prediction.

* col_name: Column to be interpolated.

* interpolation_interval: Time interval for interpolation (e.g., 3600 seconds).

* limit: Maximum allowed gap for interpolation (e.g., 144000 seconds).

Example Post-Processing Operation:

    "key": "LinearInterpolation",

    "args": {

        "col_name": "Air Temperature Prediction",

        "interpolation_interval": 3600,

        "limit": 10800

      }

### CSV Configuration
The csv_config section specifies how the final data should be formatted into a CSV file.

* csv_name: Defines the output CSV filename.

* included_columns: Lists the columns to be included in the CSV output.

Example CSV Configuration:

    "csv_name": "Laguna-Madre_Water-Level_Air-Temperature_120hrs.csv",

    "included_columns": [

        "Water Temperature Measurement",

        "Water Temperature Prediction",

        "Air Temperature Measurement",

        "Air Temperature Prediction"

       ]
