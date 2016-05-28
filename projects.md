# Project requirements 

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

# Release 2

## Goals

Create a issue management user interface, running on the browser and using exclusively the HTTP API developed for release 1 (except for loading of static content such as HTML, javascript and images).
If required, that HTTP API can be changed to cater for the release 2 requirements

## Requirements

* The start screen should show the project list.
  * From each project, it should be possible to see the project's issues.
  * It should be possible to add a project to the list.
  * It should be possible to filter the projects in the list, given a string: only the projects whose name contains this string will appear.

* On a project's issue list.
  * From each issue, it should be possible to see the issue's details.
  * It should be possible to add a new issue to the list.
  * It should be possible to filter the issues in the list, given a string: only the issues whose name contains this string will appear.
  * It should be possible to filter out the issues by state (`open` or `closed`).
  * It should be possible to sort the issues by ascending title or descending state change date.
  * The issue listing should support pagination.
  * It should be possible to list the project's tags.
  * It should be possible to add a tag to the project.

* On an issue detail.
  * It should be possible to see the comments list.
  * It should be possible to add a comment.
  * It should be possible to see the tag set.
  * It should be possible to add a project tag to the tag set.
  * It should be possible to remove a tag from the issue's tag set.

* New requirements will be added on week 10 (between May 9 and May 14).

## Delivery

* The release 2 must be delivery until May 21 (end of week 11), via the creation of a 0.2.0 tag on the GitHub repository.

# Release 3

## Goals

* Host the application on a PaaS (Platform as a Service) provider.
* Optionally, add access control to the developed system.

## Requirements

* Host the Web API on the [AppHarbor](https://appharbor.com) PaaS provider. This provider also supports hosted [SQL Server databases](https://appharbor.com/addons/sqlserver) and [MongoDB databases](https://appharbor.com/addons/mlab).

* Optionally, add access control to the Web API
  * All state changing requests must be authenticated.
  * A project, issue and comment must be associated to the identity of its creator.
  * The closing of an issue must also be associated to the identity of the requestor.   
  * Use [IdentityServer3](https://github.com/IdentityServer/IdentityServer3) to manage access tokens and delegated authentication.
  * Use the Google Identity Provider to authenticate the users. 
 
## Delivery

* The release 3 must be delivery until July 2 (two extra weeks after the end of week 15), via the creation of a 1.0.0 tag on the GitHub repository.  