# Welcome to the nunit-selenium-google-maps wiki!

## Architecture Overview
## Code Documentation
Generated with [Doxygen](https://www.doxygen.nl/)
```bash
{projectPath}/CodeDocumentation/index.html
```
## Customisation
You can change a few inputs for the test execution by modifying the values in the *.env file
```bash
{projectPath}/EnvironmentVariables/
```
Value  | Type | Manipulation
------------- | ------------- | -------------
WebElementTimeout  | int | 30 if value can't be parsed to int or value is lower than 10
ReportFolderName  | string | Only allows alphabetical values, fallback is 'Report'
GoogleMapsBaseUrl  | string | Default Url
ForcedLanguageCode  | string | Language codes must follow the [ISO 3166 standard](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes) for country codes
HeadlessExecutionFlag  | bool | true if value can't be parsed to bool

