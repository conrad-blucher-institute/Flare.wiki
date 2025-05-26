This guide is intended to help new developers understand parts of Flare that aren't self-explanatory and were left to developer discretion. It also provides a minimal walkthrough for visualizing a new model within the Flare system.

# Creating the CSPEC

The first step is to create the CSPEC. 
Information Needed:
- Chart Name: Choose a name that represents the area the data is predicting.
- CSPEC Version: At the moment, we only support version 1.0.0 of the CSPEC. If a new section is added to the CSPEC, then a new version will be introduced.
- Data Requests: Handles gathering data from different data sources through Semaphore.
    - Key: Determines whether the data request will access Semaphore’s `SemaphoreInputs` or `SemaphoreOutputLatest` endpoint.
         - SemaphoreInputs: Retrieves the specified inputs from Semaphore’s database.
         - SemaphoreOutputLatest:  Retrieves the latest prediction/output made for each specified model.
    - Args: Arguments needed to collect the specified data. This changes based on the key chosen. 
          - column_name: The name of the column that will contain the requested data.
          - model_names(Only used in SemaphoreOutputLatest): Requires one or an array of model names. Each model name will return one output. 
    - Location(Only used in SemaphoreInputs): The location of the data. These must match one of the names in Semaphore’s dataLocation table. If the required location is not in the database, a database migration must be performed to add it.
    - Source(Only used in SemaphoreInputs):  The API the data is coming from. These sources must match one of the names in Semaphore’s dataSource table. If the source is missing, a corresponding data ingestion class must be created, and a database migration must be performed to register the new source.
    - Series(Only used in SemaphoreInputs): The type of data. The series must match one of the names in Semaphore’s dataSeries table. If the series is missing, a database migration must be performed to add it.
    - Interval(Only used in SemaphoreInputs: The interval of the data in seconds (e.g., hourly).
    - Range(Only used in SemaphoreInputs): The time range of the data in hours, formatted as [from, to]. 0 represents the current time. Negative numbers indicate the past, and positive numbers indicate the future.

- PostProcessing: Defines the operations to perform after data is collected. Note: Post-processing classes that modify data must specify both an input key and an output key for the resulting data.
    - Key: The name of the post-processing class to use.
    - Args: Arguments required by the specified key. Refer to the documentation of each post-processing class for more details.

- Csv Config: Specifies the format of the final CSV sent to the frontend.
     - Csv Name:  The filename of the CSV. Follow the naming conventions used in other CSVs.
     - Included Columns: The list of final column names to include in the CSV, pulled from data request and post-processing output column names.


# Visualizing the Data

First, understand the requirements for the chart. Will it be a new page or linked inside an existing page?

  ## Creating routing to a new page
    Whether it is a new page or linked in an existing page you will need to create the routing to each page. 
    1. Go to vue-ui/src/views
    2. Create a new .vue file (e.g., AirTemperature.vue)
    3. Add a route:
       - Open vue-ui/src/router/index.js
       - Copy an existing route and update path, name, and component to match your new page
    4. Add a menu button:
       - Upload an icon to vue-ui/src/assets/images/
       - Open vue-ui/src/stores/menuStore.js
       - Add your new route to the slidingMenuOptions list with the image
   ## If You’re Linking From an Existing Page:
    1. Follow steps 1–4 above
    2. On the target page, add a Vue router link:
         `<router-link `
            `to="/air-temperature-ensemble" `
            `class="underline text-blue-600 hover:text-blue-800">`
            `here`
          `</router-link>`

  
  ## Creating the Chart with the Highcharts Library
    Highcharts Documentation: https://api.highcharts.com/highcharts/exporting.url
    Vue Documentation: https://vuejs.org/guide/introduction.html
   Steps: 
   1. Copy an existing chart page that looks similar to what you need
   2. Update:
      - csvURL: point it to your new CSV file
      - fetchAndFilterData: adjust how your data is processed for the chart
      - buildChart: edit chart settings (title, type, series, etc.)
  ## Styling the Newly Created Page
   - Use the# ` <template>` to structure and style your page
   - vue-ui/src/tailwind.config.js contains common used colors of the page and their names. Use these when styling the pages.
   - vue-ui/src/assets/tailwind.css contains animations that are commonly used through out the pages.
 

