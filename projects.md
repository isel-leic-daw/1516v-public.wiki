# Release 1

## Goals 

Create an issue management system accessible via an HTTP API.

## Domain and requirements

* Issues are organized into projects.
* A project is characterized by a name. Two different projects cannot share the same name.
* An issue is characterized at least by a title and a description.
* A issue also has a state. The set of possible state values includes `open` and `closed`.
  * If an issue is closed it can be reopened.
  * If an issue is open it can be closed.
* An issue has zero or more comments. Comments can be added and edited but not removed. The chronological issue order is relevant. Comments cannot be created on a closed issue.
* An issue can have zero or more tags, chosen from a set of project tags (e.g. `error`, `feature`, `backlog`, `todo`).
* It should be possible to add or remove tags to the set of project tags.
* Issue listing should support pagination.
* Error information should use the format described in the [Problem Details for HTTP APIs](https://tools.ietf.org/html/draft-ietf-appsawg-http-problem-03) specification.

* New requirements will be added on week 5 (between April 4 and April 9).

### Additional requirements

* The release 1 delivery must also include all the API documentation required to use it. Namely, it should be possible to create an API client just by using this documentation or the external documents referenced by it. However, the documentation should not hinder the API evolution.
 
 
 

## Delivery

* The release 1 must be delivery until April 23 (end of week 7), via the creation of a 0.1.0 tag on the GitHub repository. 