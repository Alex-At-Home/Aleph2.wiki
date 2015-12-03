# Overview

This page describes the built-in role templates used in Aleph2, and will also serve as a repository for commonly used "custom" roles

## The Permission string
The permission string is comprised of the security asset name, an action and the security asset's id or name.

`<security_asset>:<action>:<id>`

A wildcard character "*" can be used for each one of the parts of the permission string and will allow for all specific values.

_Please note that role names are just used as a simple value string._

# Built-in roles and permissions - core
## Built-in permissions - core

* ```DataBucketBean:[read|write|read,write|*]:<_id field>```
* ```DataBucketBean:[read|write|read,write|*]:<full_name - '/' is replaced with ':'>```
* ```SharedLibraryBean:[read|write|read,write|*]:<_id field>```
* ```SharedLibraryBean:[read|write|read,write|*]:<path - '/' is replaced with ':'>```

## Built-in roles - core: 
* The principal name is added as a role.

# Built-in roles and permissions - V1
## Built in permissions - V1

* ```community:[read|write|read,write|*]:<community id>```
* ```source:[read|write|read,write|*]:<source id>```

## Built-in roles - V1
* The principal name is added as a role.

# Custom roles and permissions

(None yet)