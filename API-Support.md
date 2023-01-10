# Overview
This page describes how we implement methods in Bigbone to make sure they support the existing Mastodon APIs in the best possible way.

# Mastodon Server API
Two versions of the API exists, V1 and V2, whereas most of the endpoints are still running under V1. If breaking changes occur, they implement a new method in V2 (or higher). V1 will be extended if it is possible (e.g. by adding a new field). The only endpoints that yet exist in V2 are the ones for fetching instance information and working with filters.

# Bigbone Client Library

## General Implementation Notes

## Version Awareness
- When our library is initialized, it will fetch the server version of the instance it is connecting to.
- The version is used during runtime to decide whether a specific method is supported by the server or not. If not, the library will throw
  a . 

### Response Entities
- Bigbone returns the most recent version of response entity (e.g. Status, Account, ...) which is documented on the Mastodon website. In cases, where our method calls hit an older Mastodon server that does not support a specific attribute, we will set a sensible default value in the response entity we return to the caller.
- For every Mastodon API version we provide separate response entity objects (e.g. Instance, InstanceV1, Filter, FilterV1).

### Method Signatures
- All methods are annotated using a `@MastodonMinServerVersion` runtime annotation. The goal of this annotation is to specify the minimum server version that is required in order to make this call successful. During library initialization, we fetch the server version from the instance. When the method is invoked, we compare versions and if requirements are not met, we will throw a `BigboneVersionException`. The caller can then decide how to proceed further (e.g. call another method or fail). 

## Requirements
- It must support Mastodon servers from 3.0.0 upwards
- It should be able to handle enhancements / modifications implemented in specific Mastodon server versions from 3.0.0 upwards, such as:
  - Addition of new query parameters
  - 

# General Points
