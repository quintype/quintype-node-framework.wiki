Release Notes
=============
### Deployed Components
@quintype/framework Enhancement Release

| Sno |Date| Library |version|
|-----|----|----------------|---------|
| 1 | 18-06-2021 | @quintype/framework  | v4.16.5|



### @quintype/framework enhancement Release
|_Github_id_|_Feature/Defect_|_Description_|_Toggle ON/OFF/NA_|_Automation_|QA Sign-off|DoD|Config Required|
|---------|--------|--------------|---------|----------|----------|----------|----------|
|[#451](https://github.com/quintype/ace-planning/issues/451)|Fix for adding title and other basic SEO meta tags on the app shell so that they'll be visible on the second load and when it's loaded via service worker|NA|NA|NA|Yes|Yes|No|



Automation Test Run:
|_Regression_|_Type_|_Pass/Total_|_Report_|_Comment_|
|---------|--------|--------------|------------|--------|
|SEO tests|UI| `11/11`|NA||
|Malibu Base Functional Tests|UI| `16/16`|NA||
|Malibu Advanced Functional Tests|UI| `19/20`|NA||
|Visual Tests|UI| `12/12`|NA||
|Amplib tests|UI| `20/20`|NA||

Failed Tests that are yet to be fixed: provide a list:

Malibu Advanced Functional Tests - story page infinite scroll ads - Test is flaky



