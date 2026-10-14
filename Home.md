Welcome to the com.castsoftware.uc.powercenter wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users by IT professionals experienced in operating CAST AIP platform for Application analysis.
***
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

This extension provides a support for **Informatica PowerCenter** analysis, mostly oriented in quality checks, aligned with Informatica Velocity recommendations. This is not an audit solution, but can be used as a support for internal or external quality gate.    

# Supported AIP Versions 
| AIP version  | supported | comment                                                   |
| ------------ |:---------:|-----------------------------------------------------------|
| **AIP 8.4.3+**  | ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)      |Requires AIP Core 8.4.3 and PowerCenter 2.4.0 |
| **AIP 8.3.3+**  | ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)      |including 8.3.6, 8.3.16, 8.3.18, 8.3.44 |
| AIP 8.2.x    | ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)        |        |

# Supported Console Versions 
| Console version              | onboarding | reanalysis | comment                                                   |
| ---------------------------- |:----------:|:----------:|-----------------------------------------------------------|
| Imaging Console 3.6.7-funcrel| ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)      |![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)      |Requires AIP Core 8.4.3+ , **Profiler 1.9.9** and PowerCenter 2.4.0+ |
| Imaging Console 3.x.y-funcrel| ![Unsupported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)      |![Unsupported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)      | **Profiler up to 1.9.8**  |
| Imaging Console 3.3.0-beta1+ | ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)      |![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)      |Requires AIP Core 8.4.3 and PowerCenter 2.4.0+ |
| Imaging Console 2.x.y-funcrel  | ![Unsupported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) **  |![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)      |With AIP Core 8.3.3+ till 8.3.59 and any releases of PowerCenter extension|
| Imaging Console 1.x.y-funcrel  | ![Unsupported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) **  |![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)      |With AIP Core 8.3.3+ till 8.3.59 and any releases of PowerCenter extension|

** : use CAST MS 8.3.x for onboarding, through DMT entry 'Generic Extractor'.

# Introduction
This extension has been documented on Confluence (CAST's Wiki), so each public page is exported as PDF, and attached inside the extension's **Doc** folder, instead of the traditional GitHub Wiki page. 
Common PDF are at the root of the Doc folder.
Specific PDF are stored in 2 sub-folders: 
- Specific to CMS - AIP 8.3.x  
- Specific to Imaging v3 - Core 8.4  


For internal staff, here is the reference URL on confluence : [CAST For PowerCenter](https://cast-products.atlassian.net/wiki/spaces/PTS/pages/28431738/CAST+For+PowerCenter)      

# How to start for AIP Core 8.3.x ?
1. **Download** the extension
1. Manage extension with Server Manager (this technology, being based on Universal Importer, is not supported by AIP Console v1 nor v2, 2019-2025).     
1. Preprocess the source code (PowerCenter export files) using the preprocessor BAT file
1. Deliver preprocessed source code thanks to DMT entry **"Generic Extractor"**  

# How to start for Imaging Console 3.3.0+ AIP Core 8.4.3+ ?  
1. Preprocess the source code (PowerCenter export files) using the preprocessor BAT file --> on Windows.
1. Deliver preprocessed source code in a Zip file or in a folder.  --> On Linux or Windows.

# Content of this extension
## Content of [Doc] folder    
1. **1. PWC DeliveryGuide v2.4.0.pdf**
1. **7. PWC Frequently Asked Questions v2.3.x.pdf**
1. **8. PWC Workaround for incompatible versions v2.3.x.pdf**
1. **CAST For PowerCenter - Quality Model.xlsx**
1. **PowerCenter_metrics.chm**
### Content of [Doc\Specific to CMS - AIP 8.3.x] folder  
1. **2. PWC Installation Guide v2.3.3.pdf**  
1. **3. PWC Analysis Guide v2.3.3.pdf**  
### Content of [Doc\Specific to Imaging v3 - Core 8.4] folder    
1. **3b. PWC Analysis Guide (Imaging v3 - Core 8.4).pdf**  

## Known Limitations    
* The package has not been designed for Knowledge Discovery. Analysis is supposed to be standalone (without addition of sources nor targets, even when supported by SQL Analyzer supported databases).     
* PowerCenter build SQL statements on the fly. They are not extracted since they lie in runtime logs. As such this dynamic SQL part is out of scope of current release.    

## Release Notes

## Version 2.3.1 Release Notes
* First version on CAST Extend    

## Version 2.3.2 Release Notes
* Licence text files     

## Version 2.3.3 Release Notes
* Adding the PDF export again. No change in rest of the extension.     

## Version 2.3.4 Release Notes
* FIXED SCRAIP-35019: requirement to run installScript on CSS without operator role --> Updated PWC_TOBIGINT.sql (single file impacted)  

## Version 2.4.0 Release Notes
* First release compatible for onboarding with Imaging Console (or the reverse ;-) ). 
* Enriched CentralModel_730_reduced.xml to provide a default value for column METRIC_OPTIONS, due to 8.4' CASTServerManager.jar requirements (different from ServMan.exe ones)
* Added Linux compatibility in plugin.nuspec tags (Linux for deep analysis only, the manual Preprocessing still must be performed on Windows)


## Version 2.4.1 Release Notes
* Updated all included documentation (PDF files in Doc folder) for Imaging Console V3.3.0 onboarding.
 