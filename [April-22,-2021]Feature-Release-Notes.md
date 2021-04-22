Release Notes
=============
### Deployed Components
@quintype/framework Enhancement Release

| Sno |Date| Library |version|
|-----|----|----------------|---------|
| 1 | 22-04-2021 | @quintype/framework  | v4.13.4|



### @quintype/framework enhancement Release
|_Github_id_|_Feature/Defect_|_Description_|_Toggle ON/OFF/NA_|_Automation_|QA Sign-off|DoD|Config Required|
|---------|--------|--------------|---------|----------|----------|----------|----------|
|[#379](https://github.com/quintype/ace-planning/issues/379)|Support for setting the default collection items limit|NA|NA|NA|Yes|Yes|Yes. Need to update in Black Knight config- mentioned below|



Automation Test Run:
|_Regression_|_Type_|_Pass/Total_|_Report_|_Comment_|
|---------|--------|--------------|------------|--------|
|SEO tests|UI| `11/11`|NA||
|Malibu Base Functional Tests|UI| `08/08`|NA||
|Malibu Advanced Functional Tests|UI| `19/19`|NA||
|Visual Tests|UI| `12/12`|NA||
|Amplib tests|UI| `19/20`|NA||

Failed Tests that are yet to be fixed: provide a list:
Amplib Infinite scroll: Tests are flaky

## **Configuration:**
Set the following parameters in /app/config/publisher.yml. 


  

`options:`. 

    `depth: 2`. 

    `storyLimits:`. 

      `FourColGrid: 8`. 

      `defaultTemplate: 8`. 

      `ArrowThreeColGrid: 4`. 

      `ArrowFullScreenSlider: 3`. 

    `defaultNestedLimit: 8`. 


