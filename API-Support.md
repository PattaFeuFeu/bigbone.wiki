# Overview
This page describes how we implement methods in Bigbone to make sure they support the existing Mastodon APIs in the best possible way.

# Mastodon Server API
Two versions of the API exists, V1 and V2, whereas most of the endpoints are still running under V1. If breaking changes occur, they implement a new method in V2 (or higher). V1 will be extended if it is possible (e.g. by adding a new field). The only endpoints that yet exist in V2 are the ones for fetching instance information and working with filters.

# Bigbone Client Library

## Requirements
- Bigbone must support the current and the previous major release of Mastodon server. The current version of Mastodon is 4.0.2. Based on this, Bigbone must support all releases between 3.0.0 and 4.0.2.
- Bigbone must be able to handle modifications to the current V1/V2 APIs of Mastodon server. MOdifications include:
  - Addition of new fields
  - Modification to existing fields
  - Removal of existing fields

## General Implementation Notes

### Response Entities
- Bigbone returns the most recent version of response entity (e.g. Status, Account, ...) which is documented on the Mastodon website. In cases, where our method calls hit an older Mastodon server that does not support a specific attribute, we will set a sensible default value in the response entity we return to the caller.
- For every Mastodon API version (V1, V2, ...) we provide separate response entity objects (e.g. Instance, InstanceV1, Filter, FilterV1).

### Method Signatures
- All methods are annotated using a `@MastodonMinServerVersion` runtime annotation. The goal of this annotation is to specify the minimum server version that is required in order to make this call successful. During library initialization, we fetch the server version from the instance. When the method is invoked, we compare versions and if requirements are not met, we will throw a `BigboneVersionException`. The caller can then decide how to proceed further (e.g. call another method or fail). 
- If an endpoint in V1 is newly implemented in V2, we will rename our existing method `method` to `methodV1` and implement a new method called `method` which points to the new API version. Also, the existing response object `Response` will be renamed to `ResponseV1`. A new response object targeting the new API will be introduced, called `Response`. Furthermore, method `methodV1` will be marked deprecated. 

### Error Handling
- We perform parameter checks on method invocation. If something is phishy, we throw an IllegalArgumentException.
- Based on the HTTP status code returned from the Mastodon API, we return the following execptions to the caller:
  - 401: BigboneUnauthorizedException
  - 404: BigboneNotFoundException
  - 422: BigboneUnprocessableEntityException

## Examples

