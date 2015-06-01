# Overview

This page describes how to use the existing V1 infrastructure to control V2 harvester components

# Uploading shared JARs

For each harvest technology or module JAR developed, use the File Uploader (TODO ref) to upload to V1, with the following fields:
* (binary upload)
* The title field should be the desired V2 "path" of the JAR, described as an absolute path from the "library root", eg `/app/aleph2/library` - eg `/app/aleph2/library/harvest_tech_1.jar`
* The first line of the description field should be the entry point, ie the class implementing `IHarvestTechnologyModule` - eg `com.ikanow.aleph2.test.example.ExampleHarvestTechnology`
* The second+ lines of the description fields are copied directly into the V2 library bean (`SharedLibraryBean`)
* Optionally, the final line can be in the format: "tags: tag1, tag2, ...", and each tag is copied into the V2 library bean

# Creating the Data Bucket