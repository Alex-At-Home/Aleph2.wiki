TODO write up the different cases where passthrough service is useful:
* Debugging
* Batch enrichment pipelines where all the processing has been performed in the harvester
* Group not at the start: PASS->(group)JS
* Load balancing: JS->(group)PASS->JS
* Deduplication scenarios: JS1->(group)JS2->DEDUP(JS3)

TODO configuration