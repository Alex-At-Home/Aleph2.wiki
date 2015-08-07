# Overview

The purpose of this page is to describe the requirements for the Aleph2 security service, together with some thoughts on design and implementation.

# Requirements

## Top level requirements

* Provide 2 different authorization routes:
   * For "internal" assets (such as buckets) authenticated via an internal security service
      * _Example: can a user access a given bucket or shared library object?_
      * (initially this will be backed by the v1 management database - later this will also eventually back to a plugin)
   * For other assets route directly to an external security service (eg LDAP/SAML)
      * _Example: a harvest developer wishes to restrict access to certain parts of the file system/TCP port access to certain users (user groups?) - he protects the desired action with a token that can then be duplicated in the back-end service (eg LDAP)_
      * As a result of this requirement, the architecture should be "compliant" (whatever that means) with LDAP/SAML (?)
   * The system should (eventually) support federation (eg users on one cluster can be assigned permissions in a different cluster)
   * For buckets the access will be hierarchical like a file system
      * By default (ie unless overridden) lower level buckets will inherit their access restrictions from their parent

## Lower level requirements

High priority, ie "phase 1":

   * Only administrators can upload libraries
      * (in the v1 context this means that the v1/v2 sync service will ignore otherwise valid buckets not uploaded by a v1 admin)
   * Users and buckets (via their owner ids) can only access shared libraries if they have read permission
      * (As noted above, write permission is only assigned to administrators.)
   * Internal assets can be given access rights from either v1 user groups or v1 communities/data groups
      * in the latter case, the groups are converted into user groups and users at check time (potentially with caching)
   * Bucket access:
      * Users can only access a bucket if they have specific read access to the bucket ... or the bucket has no specific permissions but the user has read access to the first parent bucket with specific read access
      * Users can only access a bucket if they have specific read access to the bucket ... or the bucket has no specific permissions but the user has write access to the first parent bucket with specific write access
      * Users can only create buckets if they have read permission all the way up the hierarchy and write permission in the immediate hierarchy
   * Integrated "External technologies" (ie things with Aleph2 contexts) will inherit their access rights from the bucket owner (ie all the assets available from the contexts -such as access to the underlying data services- will be wrapped in an authorization layer by default, though the developer will be able to override this)
   * An "analytics bucket" can only read from other buckets if the user that owns it has access rights to those buckets

Medium priority, ie "phase 2":

   * TODO admin registerd security for external assets
   * All security lookups will use caches