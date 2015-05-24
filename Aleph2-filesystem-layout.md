TODO in progress

# Distributed filesystem layout

## Library

TODO descriptions

* `/app/aleph2/`
  * `library/`
    * `access/`
    * `analytics/`
      * `tech/`
      * `module/`
    * `import/`
      * `harvest/`
        * `tech/`
        * `module/`
      * `enrichment/`
        * `tech/`
        * `module/`

## Shared configuration

TODO descriptions

* `/app/aleph2/`
  * `config/`
    * `services/`
      * `<service_name>/`
    * `library/`
      * `<technology_name>/`
      * `<module_name>/`
    * `managers/`
      * `<manager_name>/`

## Buckets and data

TODO descriptions

* `/app/aleph2/`
  * `data/`
    * `<misc path>/`
      * `<bucket_name>/`
        * `managed_bucket/`
          * `logs/`
            * `harvest/`
              * TODO timeslices
            * `enrichment/`
              * TODO timeslices
            * `storage/`
              * TODO timeslices
          * `library/`
            * (see "global" library, above)
          * `assets/`
            * TODO docs, spreadsheets, knowledge graph, 
          * `import/`
            * `temp/`
            * `stored/`
              * `raw/` 
                * TODO timeslices
              * `json/` 
                * TODO timeslices
              * `processed/` 
                * TODO timeslices
            * `ready/`

# Local filesystem layout

TODO