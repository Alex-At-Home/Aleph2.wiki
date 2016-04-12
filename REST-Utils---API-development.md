Implementation Thoughts:

We want to allow access to these areas via a generic API:

1. Management DB

 1A. Bucket Store
 
 1B. Bucket Status

 1C. Shared Library

 1D. Bucket State (harvest|enrich|analytic)

 1E. Library State (TODO get clarity on this)

2. Bucket Data Services Crud (e.g. bucketX.search_index_service)

We can support 1 endpoint that parses the url to point to the correct services (or just 2 endpoints, one for each type if they are sufficiently different in the end?)

`http://API_SERVER/aleph2_api/<service.read|write.identifier>`

or (if we can't route easily with /*/*/* and get the distinct pieces easily)

`http://API_SERVER/aleph2_api/<service>/<read|write>/<identifier>`

Where:
SERVICE = name of service we want to get
* management_db (1)
* data_service (2)

READ|WRITE = type of crud service we want returned (because permissions vary on services)
* read = get read only crud e.g. service_context(service).getReadableCrud(...)
* write = get writable crud e.g. service_context(service).getWritableCrud(...)

IDENTIFIER = which crud to grab
management_db
 * bucket_store = bucket crud service
 * bucket_status = bucket status crud service
 * shared_library = shared library crud service
 * bucket_state (harvest|enrich|analytics) = bucket state crud service?
 * library_state = library state crud service?
data_service
 * search_index = search index service
 * storage = storage service
 * etc, etc for each service


 Query/Params/Reponse
 bucket store:
` GET - get a bucket`
  `URL PARAM? - ID `
  `DATA - Queryspec json`
 `POST - insert a new bucket via post data (update if an id/full_name is included or just fail out say you need to PUT because it already exists?)`
  `DATA - bucket json`
 `PUT - update an existing bucket (must give id or queryspec)`
  `URL PARAM - ID`
  `DATA - queryspec json + updatespec json`
 `DELETE - remove bucket`
  `URL PARAM - ID`
  `DATA - queryspec json`
