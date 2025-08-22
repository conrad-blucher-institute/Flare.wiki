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
        * SemaphoreInput: Requests data inputs from Semaphore: https://github.com/conrad-blucher-institute/semaphore.
        * SemaphoreOutputLatest: Requests the latest Output from Semaphore.

* args: Contains the parameters for data retrieval specefied for each key:

SemaphoreInputs:
   * column_name: Name of the column in the output CSV.

   * location: Specifies the geographic location for data collection.

   * source: Indicates the data provider (e.g., NOAATANDC, NDFD_EXP).

   * series: Defines the data series to fetch (e.g., dWaterTmp, pAirTemp).

   * interval: The data sampling interval in seconds.

   * range: Specifies the time range for data retrieval (e.g., [-144, 0] for past 144 hours, [0, 120] for future 120 hours).

SemaphoreOutputLatest:
   * column_name: Name of the column that will hold this data.
   * model_names: Lists models contributing to a prediction.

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
      args:
       * measurement_col_key: Name of the column with measured data.
       * prediction_col_key: Name of the column with predicted data.

  * ArithmeticOperation: Performs an arithmetic operation on columns in a data frame. Such as addition, multiplication, subtraction, division, and modulo.
       args:
       * op: Operation to be used. For example, addition.
       * left_col_key: The key the column that will be on the left side of the operation.
       * right_col_key: The key for the column on the right side of the operation.
       * out_col_key: The key to save the column under.

  * Combine: Combines two columns
      args:
      * left_col_key: The key the column that will be on the left side of the operation.
      * right_col_key: The key for the column on the right side of the operation.

  * ImmediateArithmeticOperation: Performs an arithmetic operation on columns in a data frame in comparison to a constant. Such as addition, multiplication, subtraction, division, and modulo.
      args:
       * op: Operation to be used. For example, addition.
       * left_col_key: The key the column that will be on the left side of the operation.
       * value: The right operands value.
       * out_col_key: The key to save the column under.

   * LinearInterpolation: Applies interpolation to fill missing values at specified intervals.
      args:
       * col_name: Name of the column that holds the data.
       * interpolation_interval(seconds):  The interval of time between each interpolated value.
       * limit: The number of consecutive NaNs in a row to interpolate.

   * Percentile: Calculates a given percentile value based on ensemble data in a row. 
      args:
       * col_key: The name of the column that holds the data.
       * percentile: The percentile to compute, for example, 50 for the 50th percentile.
       * output_col_key: The column that the percentile calculation is saved to. "value" will be appended to what is written in this field. 
     
   * RowStatistics: Calculates the minimum, maximum, and median, of ensemble data in a row. 
      args:
       * metrics: The statistical value to compute, for example, "median".
       * col_name: The name of the column that holds the data.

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
