The input excel should be structured as following worksheets,

- *Base_Config:*  Contains global configs that are required for the test. 
- *Test_Suites:*  Logical grouping of similar test scenarios.
- *Test_Definitions:* Contains the list of Services API definitions for the Rest Application which needs to test.
- *Test_Scenarios:* Contains the actual scenarios to be tested. This could make use of one or more APIs defined in the _Test_Definitions_.

## Base_Config:

Base_config sheet, should contain the basic necessary information on the Rest Application which needs to be tested . In the sheets the headers are sectioned in Rows . Each Row first Cell will be a header.

Below Table shows the list of headers, description, format and examples for better understanding.

| Header Name | Description | Type | Mandatory | Examples |
| ------ | ------ | ------ | ------ | ------ |
| app_name | Give a name to the Rest Application which needs to be Tested.  | String | Optional |PetStore Test Application |
| base_url |The URL of the Rest Application which needs to test, should be in the format  <protocol>://<host>:<port>/<base_path> | String | Mandatory | https://myservice.io/v2
| default_headers | Default headers which will be added to each of the RestAPI request headers which need to be tested. Should be Json format. | Json | Optional | {"Content-Type":"application/json","Accept":"application/json"}


