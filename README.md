This repository contains a client library for LaunchDarkly's REST API. This client was automatically
generated from our [OpenAPI specification](https://app.launchdarkly.com/api/v2/openapi.json) using a [code generation library](https://github.com/launchdarkly/ld-openapi).

This REST API is for custom integrations, data export, or automating your feature flag workflows. *DO NOT* use this client library to include feature flags in your web or mobile application. To integrate feature flags with your application, read the [SDK documentation](https://docs.launchdarkly.com/sdk).

This client library is only compatible with the latest version of our REST API. Previous versions of this client library are compatible with earlier versions of our REST API. When you create an access token, you can set the REST API version associated with the token. By default, API requests you send using the token will use the specified API version. To learn more, read [Versioning](https://apidocs.launchdarkly.com/#section/Overview/Versioning).
View our [sample code](#sample-code) for example usage.

# Go API client for ldapi

This documentation describes the LaunchDarkly REST API. To access the complete OpenAPI spec directly, use [Get OpenAPI spec](https://launchdarkly.com/docs/api/other/get-openapi-spec).

To learn how to use LaunchDarkly using the user interface (UI) instead, read our [product documentation](https://launchdarkly.com/docs/home).

## Authentication

The LaunchDarkly REST API uses the HTTPS protocol with a minimum TLS version of 1.2.

All REST API resources are authenticated with either [personal or service access tokens](https://launchdarkly.com/docs/home/account/api), or session cookies. Other authentication mechanisms are not supported. You can manage personal access tokens on your [**Authorization**](https://app.launchdarkly.com/settings/authorization) page in the LaunchDarkly UI.

LaunchDarkly also has SDK keys, mobile keys, and client-side IDs that are used by our server-side SDKs, mobile SDKs, and JavaScript-based SDKs, respectively. **These keys cannot be used to access our REST API**. These keys are environment-specific, and can only perform read-only operations such as fetching feature flag settings.

| Auth mechanism                                                                                  | Allowed resources                                                                                     | Use cases                                          |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| [Personal or service access tokens](https://launchdarkly.com/docs/home/account/api) | Can be customized on a per-token basis                                                                | Building scripts, custom integrations, data export. |
| SDK keys                                                                                        | Can only access read-only resources specific to server-side SDKs. Restricted to a single environment. | Server-side SDKs                     |
| Mobile keys                                                                                     | Can only access read-only resources specific to mobile SDKs, and only for flags marked available to mobile keys. Restricted to a single environment.           | Mobile SDKs                                        |
| Client-side ID                                                                                  | Can only access read-only resources specific to JavaScript-based client-side SDKs, and only for flags marked available to client-side. Restricted to a single environment.           | Client-side JavaScript                             |

> #### Keep your access tokens and SDK keys private
>
> Access tokens should _never_ be exposed in untrusted contexts. Never put an access token in client-side JavaScript, or embed it in a mobile application. LaunchDarkly has special mobile keys that you can embed in mobile apps. If you accidentally expose an access token or SDK key, you can reset it from your [**Authorization**](https://app.launchdarkly.com/settings/authorization) page.
>
> The client-side ID is safe to embed in untrusted contexts. It's designed for use in client-side JavaScript.

### Authentication using request header

The preferred way to authenticate with the API is by adding an `Authorization` header containing your access token to your requests. The value of the `Authorization` header must be your access token.

Manage personal access tokens from the [**Authorization**](https://app.launchdarkly.com/settings/authorization) page.

### Authentication using session cookie

For testing purposes, you can make API calls directly from your web browser. If you are logged in to the LaunchDarkly application, the API will use your existing session to authenticate calls.

Depending on the permissions granted as part of your [role](https://launchdarkly.com/docs/home/account/roles), you may not have permission to perform some API calls. You will receive a `401` response code in that case.

> ### Modifying the Origin header causes an error
>
> LaunchDarkly validates that the Origin header for any API request authenticated by a session cookie matches the expected Origin header. The expected Origin header is `https://app.launchdarkly.com`.
>
> If the Origin header does not match what's expected, LaunchDarkly returns an error. This error can prevent the LaunchDarkly app from working correctly.
>
> Any browser extension that intentionally changes the Origin header can cause this problem. For example, Cross-Origin Resource Sharing (CORS) extensions used during development can modify the Origin header and cause the app to fail.
>
> To prevent this error, do not modify your Origin header.
>
> LaunchDarkly does not require origin matching when authenticating with an access token, so this issue does not affect normal API usage.

## Representations

All resources expect and return JSON response bodies. Error responses also send a JSON body. To learn more about the error format of the API, read [Errors](https://launchdarkly.com/docs/api#errors).

In practice this means that you always get a response with a `Content-Type` header set to `application/json`.

In addition, request bodies for `PATCH`, `POST`, and `PUT` requests must be encoded as JSON with a `Content-Type` header set to `application/json`.

Unless an endpoint's documentation says otherwise, the API ignores request body fields that are not part of that endpoint's request schema, and does not return an error for them. A successful response does not mean that every field you sent was applied. To confirm the result, check the response body.

### Summary and detailed representations

When you fetch a list of resources, the response includes only the most important attributes of each resource. This is a _summary representation_ of the resource. When you fetch an individual resource, such as a single feature flag, you receive a _detailed representation_ of the resource.

The best way to find a detailed representation is to follow links. Every summary representation includes a link to its detailed representation.

### Expanding responses

Sometimes the detailed representation of a resource does not include all of the attributes of the resource by default. If this is the case, the request method will clearly document this and describe which attributes you can include in an expanded response.

To include the additional attributes, append the `expand` request parameter to your request and add a comma-separated list of the attributes to include. For example, when you append `?expand=members,maintainers` to the [Get team](https://launchdarkly.com/docs/api/teams/get-team) endpoint, the expanded response includes both of these attributes.

### Links and addressability

The best way to navigate the API is by following links. These are attributes in representations that link to other resources. The API always uses the same format for links:

- Links to other resources within the API are encapsulated in a `_links` object
- If the resource has a corresponding link to HTML content on the site, it is stored in a special `_site` link

Each link has two attributes:

- An `href`, which contains the URL
- A `type`, which describes the content type

For example, a feature resource might return the following:

```json
{
  \"_links\": {
    \"parent\": {
      \"href\": \"/api/features\",
      \"type\": \"application/json\"
    },
    \"self\": {
      \"href\": \"/api/features/sort.order\",
      \"type\": \"application/json\"
    }
  },
  \"_site\": {
    \"href\": \"/features/sort.order\",
    \"type\": \"text/html\"
  }
}
```

From this, you can navigate to the parent collection of features by following the `parent` link, or navigate to the site page for the feature by following the `_site` link.

Collections are always represented as a JSON object with an `items` attribute containing an array of representations. Like all other representations, collections have `_links` defined at the top level.

Paginated collections include `first`, `last`, `next`, and `prev` links containing a URL with the respective set of elements in the collection.

## Updates

Resources that accept partial updates use the `PATCH` verb. Most resources support the [JSON patch](https://launchdarkly.com/docs/api#updates-using-json-patch) format. Some resources also support the [JSON merge patch](https://launchdarkly.com/docs/api#updates-using-json-merge-patch) format, and some resources support the [semantic patch](https://launchdarkly.com/docs/api#updates-using-semantic-patch) format, which is a way to specify the modifications to perform as a set of executable instructions. Each resource supports optional [comments](https://launchdarkly.com/docs/api#updates-with-comments) that you can submit with updates. Comments appear in outgoing webhooks, the audit log, and other integrations.

When a resource supports both JSON patch and semantic patch, we document both in the request method. However, the specific request body fields and descriptions included in our documentation only match one type of patch or the other.

### Updates using JSON patch

[JSON patch](https://datatracker.ietf.org/doc/html/rfc6902) is a way to specify the modifications to perform on a resource. JSON patch uses paths and a limited set of operations to describe how to transform the current state of the resource into a new state. JSON patch documents are always arrays, where each element contains an operation, a path to the field to update, and the new value.

For example, in this feature flag representation:

```json
{
    \"name\": \"New recommendations engine\",
    \"key\": \"engine.enable\",
    \"description\": \"This is the description\",
    ...
}
```
You can change the feature flag's description with the following patch document:

```json
[{ \"op\": \"replace\", \"path\": \"/description\", \"value\": \"This is the new description\" }]
```

You can specify multiple modifications to perform in a single request. You can also test that certain preconditions are met before applying the patch:

```json
[
  { \"op\": \"test\", \"path\": \"/version\", \"value\": 10 },
  { \"op\": \"replace\", \"path\": \"/description\", \"value\": \"The new description\" }
]
```

The above patch request tests whether the feature flag's `version` is `10`, and if so, changes the feature flag's description.

Attributes that are not editable, such as a resource's `_links`, have names that start with an underscore.

### Updates using JSON merge patch

[JSON merge patch](https://datatracker.ietf.org/doc/html/rfc7386) is another format for specifying the modifications to perform on a resource. JSON merge patch is less expressive than JSON patch. However, in many cases it is simpler to construct a merge patch document. For example, you can change a feature flag's description with the following merge patch document:

```json
{
  \"description\": \"New flag description\"
}
```

### Updates using semantic patch

Some resources support the semantic patch format. A semantic patch is a way to specify the modifications to perform on a resource as a set of executable instructions.

Semantic patch allows you to be explicit about intent using precise, custom instructions. In many cases, you can define semantic patch instructions independently of the current state of the resource. This can be useful when defining a change that may be applied at a future date.

To make a semantic patch request, you must append `domain-model=launchdarkly.semanticpatch` to your `Content-Type` header.

Here's how:

```
Content-Type: application/json; domain-model=launchdarkly.semanticpatch
```

If you call a semantic patch resource without this header, you will receive a `400` response because your semantic patch will be interpreted as a JSON patch.

The body of a semantic patch request takes the following properties:

* `comment` (string): (Optional) A description of the update.
* `environmentKey` (string): (Required for some resources only) The environment key.
* `instructions` (array): (Required) A list of actions the update should perform. Each action in the list must be an object with a `kind` property that indicates the instruction. If the instruction requires parameters, you must include those parameters as additional fields in the object. The documentation for each resource that supports semantic patch includes the available instructions and any additional parameters.

For example:

```json
{
  \"comment\": \"optional comment\",
  \"instructions\": [ {\"kind\": \"turnFlagOn\"} ]
}
```

Semantic patches are not applied partially; either all of the instructions are applied or none of them are. If **any** instruction is invalid, the endpoint returns an error and will not change the resource. If all instructions are valid, the request succeeds and the resources are updated if necessary, or left unchanged if they are already in the state you request.

### Updates with comments

You can submit optional comments with `PATCH` changes.

To submit a comment along with a JSON patch document, use the following format:

```json
{
  \"comment\": \"This is a comment string\",
  \"patch\": [{ \"op\": \"replace\", \"path\": \"/description\", \"value\": \"The new description\" }]
}
```

To submit a comment along with a JSON merge patch document, use the following format:

```json
{
  \"comment\": \"This is a comment string\",
  \"merge\": { \"description\": \"New flag description\" }
}
```

To submit a comment along with a semantic patch, use the following format:

```json
{
  \"comment\": \"This is a comment string\",
  \"instructions\": [ {\"kind\": \"turnFlagOn\"} ]
}
```

## Errors

The API always returns errors in a common format. Here's an example:

```json
{
  \"code\": \"invalid_request\",
  \"message\": \"A feature with that key already exists\",
  \"id\": \"30ce6058-87da-11e4-b116-123b93f75cba\"
}
```

The `code` indicates the general class of error. The `message` is a human-readable explanation of what went wrong. The `id` is a unique identifier. Use it when you're working with LaunchDarkly Support to debug a problem with a specific API call.

### HTTP status error response codes

| Code | Definition        | Description                                                                                       | Possible Solution                                                |
| ---- | ----------------- | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| 400  | Invalid request       | The request cannot be understood.                                    | Ensure JSON syntax in request body is correct.                   |
| 401  | Invalid access token      | Requestor is unauthorized or does not have permission for this API call.                                                | Ensure your API access token is valid and has the appropriate permissions.                                     |
| 403  | Forbidden         | Requestor does not have access to this resource.                                                | Ensure that the account member or access token has proper permissions set. |
| 404  | Invalid resource identifier | The requested resource is not valid. | Ensure that the resource is correctly identified by ID or key. |
| 405  | Method not allowed | The request method is not allowed on this resource. | Ensure that the HTTP verb is correct. |
| 409  | Conflict          | The API request can not be completed because it conflicts with a concurrent API request. | Retry your request.                                              |
| 422  | Unprocessable entity | The API request can not be completed because the update description can not be understood. | Ensure that the request body is correct for the type of patch you are using, either JSON patch or semantic patch.
| 429  | Too many requests | Read [Rate limiting](https://launchdarkly.com/docs/api#rate-limiting).                                               | Wait and try again later.                                        |

## CORS

The LaunchDarkly API supports Cross Origin Resource Sharing (CORS) for AJAX requests from any origin. If an `Origin` header is given in a request, it will be echoed as an explicitly allowed origin. Otherwise the request returns a wildcard, `Access-Control-Allow-Origin: *`. For more information on CORS, read the [CORS W3C Recommendation](http://www.w3.org/TR/cors). Example CORS headers might look like:

```http
Access-Control-Allow-Headers: Accept, Content-Type, Content-Length, Accept-Encoding, Authorization
Access-Control-Allow-Methods: OPTIONS, GET, DELETE, PATCH
Access-Control-Allow-Origin: *
Access-Control-Max-Age: 300
```

You can make authenticated CORS calls just as you would make same-origin calls, using either [token or session-based authentication](https://launchdarkly.com/docs/api#authentication). If you are using session authentication, you should set the `withCredentials` property for your `xhr` request to `true`. You should never expose your access tokens to untrusted entities.

## Rate limiting

We use several rate-limiting strategies to ensure the availability of our APIs. Rate-limited calls to our APIs return a `429` status code and include headers to indicate the current rate limit status. The specific headers returned depend on the API route that was called. Limits differ based on the route, authentication mechanism, and other factors.

Each set of headers below appears only when the corresponding limit is being enforced for your call. A given route may be subject to any combination of these limits, so a response can include one, several, or none of these headers. A missing header indicates that the limit was not applied to this specific call; it does not necessarily indicate that the limit does not exist. To reduce usage before hitting a `429` status, program against whichever rate limit headers are present rather than expecting a specific header.

We do not publicly document the specific number of calls permitted by any of these limits, and these limits may change. We encourage clients to program against the specification and rely on the headers described below, rather than hardcoding the current limits.

> ### Rate limiting and SDKs
>
> LaunchDarkly SDKs are never rate limited and do not use the API endpoints defined here. LaunchDarkly uses a different set of approaches, including streaming/server-sent events and a global CDN, to ensure availability to the routes used by LaunchDarkly SDKs.

### Global rate limits

Authenticated requests are subject to a global limit. This is the maximum number of calls that your account can make to the API per ten seconds. All service and personal access tokens on the account share this limit, so exceeding the limit with one access token will impact other tokens. Calls that are subject to global rate limits may return the headers below:

| Header name                    | Description                                                                      |
| ------------------------------ | -------------------------------------------------------------------------------- |
| `X-Ratelimit-Global-Limit`     | The maximum number of requests the account is permitted to make per ten seconds. |
| `X-Ratelimit-Global-Remaining` | The number of requests remaining in the current global rate limit window.        |
| `X-Ratelimit-Reset`            | The time at which the current rate limit window resets in epoch milliseconds.    |

### Route-level rate limits

Some authenticated routes have custom rate limits. These also reset every ten seconds. Any service or personal access tokens hitting the same route share this limit, so exceeding the limit with one access token may impact other tokens. Calls that are subject to route-level rate limits return the headers below:

| Header name                   | Description                                                                                           |
| ----------------------------- | ----------------------------------------------------------------------------------------------------- |
| `X-Ratelimit-Route-Limit`     | The maximum number of requests to the current route permitted per ten seconds.           |
| `X-Ratelimit-Route-Remaining` | The number of requests remaining for the current route in the current rate limit window. |
| `X-Ratelimit-Reset`           | The time at which the current rate limit window resets in epoch milliseconds.            |

A _route_ represents a specific URL pattern and verb. For example, the [Delete environment](https://launchdarkly.com/docs/api/environments/delete-environment) endpoint is considered a single route, and each call to delete an environment counts against your route-level rate limit for that route.

### Access token rate limits

Some calls are rate limited per access token. Unlike the global and route-level limits, this limit applies to a single service or personal access token on its own. Exceeding a limit with one access token does not affect other tokens on the account. Calls that are subject to access token rate limits return these headers:

| Header name                        | Description                                                                             |
| ---------------------------------- | --------------------------------------------------------------------------------------- |
| `X-Ratelimit-Auth-Token-Limit`     | The maximum number of requests the access token can make per ten seconds.               |
| `X-Ratelimit-Auth-Token-Remaining` | The number of requests remaining for the access token in the current rate limit window. |
| `X-Ratelimit-Auth-Token-Reset`     | The time at which the current rate limit window resets in epoch milliseconds.           |

Unlike the other rate limits, access token rate limits report their own reset time in the `X-Ratelimit-Auth-Token-Reset` header instead of in `X-Ratelimit-Reset`.

### IP-based rate limiting

We also employ IP-based rate limiting on some API routes. If you hit an IP-based rate limit, your API response will include a `Retry-After` header indicating how long to wait before re-trying the call. Clients must wait at least `Retry-After` seconds before making additional calls to our API, and should employ jitter and backoff strategies to avoid triggering rate limits again.

## OpenAPI (Swagger) and client libraries

We have a [complete OpenAPI (Swagger) specification](https://app.launchdarkly.com/api/v2/openapi.json) for our API.

We auto-generate multiple client libraries based on our OpenAPI specification. To learn more, visit the [collection of client libraries on GitHub](https://github.com/search?q=topic%3Alaunchdarkly-api+org%3Alaunchdarkly&type=Repositories). Alternatively, you can use the specification to generate client libraries to interact with our REST API in your language of choice. Or, you can refer to our API endpoints' documentation for guidance on how to make requests with a common HTTP library in your language of choice.

Our OpenAPI specification is supported by several API-based tools such as Postman and Insomnia. In many cases, you can directly import our specification to explore our APIs.

## Method overriding

Some firewalls and HTTP clients restrict the use of verbs other than `GET` and `POST`. In those environments, our API endpoints that use `DELETE`, `PATCH`, and `PUT` verbs are inaccessible.

To avoid this issue, our API supports the `X-HTTP-Method-Override` header, allowing clients to \"tunnel\" `DELETE`, `PATCH`, and `PUT` requests using a `POST` request.

For example, to call a `PATCH` endpoint using a `POST` request, you can include `X-HTTP-Method-Override:PATCH` as a header.

## Beta resources

We sometimes release new API resources in **beta** status before we release them with general availability.

Resources that are in beta are still undergoing testing and development. They may change without notice, including becoming backwards incompatible.

We try to promote resources into general availability as quickly as possible. This happens after sufficient testing and when we're satisfied that we no longer need to make backwards-incompatible changes.

We mark beta resources with a \"Beta\" callout in our documentation, pictured below:

> ### This feature is in beta
>
> To use this feature, pass in a header including the `LD-API-Version` key with value set to `beta`. Use this header with each call. To learn more, read [Beta resources](https://launchdarkly.com/docs/api#beta-resources).
>
> Resources that are in beta are still undergoing testing and development. They may change without notice, including becoming backwards incompatible.

### Using beta resources

To use a beta resource, you must include a header in the request. If you call a beta resource without this header, you receive a `403` response.

Use this header:

```
LD-API-Version: beta
```

## Federal and EU environments

In addition to the commercial versions, LaunchDarkly offers instances for federal agencies and those based in the European Union (EU).

### Federal environments

The version of LaunchDarkly that is available on domains controlled by the United States government is different from the version of LaunchDarkly available to the general public. If you are an employee or contractor for a United States federal agency and use LaunchDarkly in your work, you likely use the federal instance of LaunchDarkly.

If you are working in the federal instance of LaunchDarkly, the base URI for each request is `https://app.launchdarkly.us`.

To learn more, read [LaunchDarkly in federal environments](https://launchdarkly.com/docs/home/infrastructure/federal).

### EU environments

The version of LaunchDarkly that is available in the EU is different from the version of LaunchDarkly available to other regions. If you are based in the EU, you likely use the EU instance of LaunchDarkly. The LaunchDarkly EU instance complies with EU data residency principles, including the protection and confidentiality of EU customer information.

If you are working in the EU instance of LaunchDarkly, the base URI for each request is `https://app.eu.launchdarkly.com`.

To learn more, read [LaunchDarkly in the European Union (EU)](https://launchdarkly.com/docs/home/infrastructure/eu).

## Versioning

We try hard to keep our REST API backwards compatible, but we occasionally have to make backwards-incompatible changes in the process of shipping new features. These breaking changes can cause unexpected behavior if you don't prepare for them accordingly.

Updates to our REST API include support for the latest features in LaunchDarkly. We also release a new version of our REST API every time we make a breaking change. We provide simultaneous support for multiple API versions so you can migrate from your current API version to a new version at your own pace.

### Setting the API version per request

You can set the API version on a specific request by sending an `LD-API-Version` header, as shown in the example below:

```
LD-API-Version: 20240415
```

The header value is the version number of the API version you would like to request. The number for each version corresponds to the date the version was released in `yyyymmdd` format. In the example above the version `20240415` corresponds to April 15, 2024.

### Setting the API version per access token

When you create an access token, you must specify a specific version of the API to use. This ensures that integrations using this token cannot be broken by version changes.

Tokens created before versioning was released have their version set to `20160426`, which is the version of the API that existed before the current versioning scheme, so that they continue working the same way they did before versioning.

If you would like to upgrade your integration to use a new API version, you can explicitly set the header described above.

> ### Best practice: Set the header for every client or integration
>
> We recommend that you set the API version header explicitly in any client or integration you build.
>
> Only rely on the access token API version during manual testing.

### API version changelog

<table>
  <tr>
    <th>Version</th>
    <th>Changes</th>
    <th>End of life (EOL)</th>
  </tr>
  <tr>
    <td>`20240415`</td>
    <td>
      <ul><li>Changed several endpoints from unpaginated to paginated. Use the `limit` and `offset` query parameters to page through the results.</li> <li>Changed the [list access tokens](https://launchdarkly.com/docs/api/access-tokens/get-tokens) endpoint: <ul><li>Response is now paginated with a default limit of `25`</li></ul></li> <li>Changed the [list account members](https://launchdarkly.com/docs/api/account-members/get-members) endpoint: <ul><li>The `accessCheck` filter is no longer available</li></ul></li> <li>Changed the [list custom roles](https://launchdarkly.com/docs/api/custom-roles/get-custom-roles) endpoint: <ul><li>Response is now paginated with a default limit of `20`</li></ul></li> <li>Changed the [list feature flags](https://launchdarkly.com/docs/api/feature-flags/get-feature-flags) endpoint: <ul><li>Response is now paginated with a default limit of `20`</li><li>The `environments` field is now only returned if the request is filtered by environment, using the `filterEnv` query parameter</li><li>The `followerId`, `hasDataExport`, `status`, `contextKindTargeted`, and `segmentTargeted` filters are no longer available</li><li>The `compare` query parameter is no longer available</li></ul></li> <li>Changed the [list segments](https://launchdarkly.com/docs/api/segments/get-segments) endpoint: <ul><li>Response is now paginated with a default limit of `20`</li></ul></li> <li>Changed the [list teams](https://launchdarkly.com/docs/api/teams/get-teams) endpoint: <ul><li>The `expand` parameter no longer supports including `projects` or `roles`</li><li>In paginated results, the maximum page size is now 100</li></ul></li> <li>Changed the [get workflows](https://launchdarkly.com/docs/api/workflows/get-workflows) endpoint: <ul><li>Response is now paginated with a default limit of `20`</li><li>The `_conflicts` field in the response is no longer available</li></ul></li> </ul>
    </td>
    <td>Current</td>
  </tr>
  <tr>
    <td>`20220603`</td>
    <td>
      <ul><li>Changed the [list projects](https://launchdarkly.com/docs/api/projects/get-projects) return value:<ul><li>Response is now paginated with a default limit of `20`.</li><li>Added support for filter and sort.</li><li>The project `environments` field is now expandable. This field is omitted by default.</li></ul></li><li>Changed the [get project](https://launchdarkly.com/docs/api/projects/get-project) return value:<ul><li>The `environments` field is now expandable. This field is omitted by default.</li></ul></li></ul>
    </td>
    <td>2025-04-15</td>
  </tr>
  <tr>
    <td>`20210729`</td>
    <td>
      <ul><li>Changed the [create approval request](https://launchdarkly.com/docs/api/approvals/post-approval-request) return value. It now returns HTTP Status Code `201` instead of `200`.</li><li> Changed the [get user](https://launchdarkly.com/docs/api/users/get-user) return value. It now returns a user record, not a user. </li><li>Added additional optional fields to environment, segments, flags, members, and segments, including the ability to create big segments. </li><li> Added default values for flag variations when new environments are created. </li><li>Added filtering and pagination for getting flags and members, including `limit`, `number`, `filter`, and `sort` query parameters. </li><li>Added endpoints for expiring user targets for flags and segments, scheduled changes, access tokens, Relay Proxy configuration, integrations and subscriptions, and approvals. </li></ul>
    </td>
    <td>2023-06-03</td>
  </tr>
  <tr>
    <td>`20191212`</td>
    <td>
      <ul><li>[List feature flags](https://launchdarkly.com/docs/api/feature-flags/get-feature-flags) now defaults to sending summaries of feature flag configurations, equivalent to setting the query parameter `summary=true`. Summaries omit flag targeting rules and individual user targets from the payload. </li><li> Added endpoints for flags, flag status, projects, environments, audit logs, members, users, custom roles, segments, usage, streams, events, and data export. </li></ul>
    </td>
    <td>2022-07-29</td>
  </tr>
  <tr>
    <td>`20160426`</td>
    <td>
      <ul><li>Initial versioning of API. Tokens created before versioning have their version set to this.</li></ul>
    </td>
    <td>2020-12-12</td>
  </tr>
</table>

To learn more about how EOL is determined, read the LaunchDarkly [End of Life (EOL) Policy](https://launchdarkly.com/policies/end-of-life-policy/).


## Overview
This API client was generated by the [OpenAPI Generator](https://openapi-generator.tech) project.  By using the [OpenAPI-spec](https://www.openapis.org/) from a remote server, you can easily generate an API client.

- API version: 2.0
- Package version: 27
- Generator version: 7.18.0
- Build package: org.openapitools.codegen.languages.GoClientCodegen
For more information, please visit [https://support.launchdarkly.com](https://support.launchdarkly.com)

## Installation

Install the following dependencies:

```sh
go get github.com/stretchr/testify/assert
go get golang.org/x/net/context
```

Put the package under your project folder and add the following in import:

```go
import ldapi "github.com/launchdarkly/api-client-go"
```

To use a proxy, set the environment variable `HTTP_PROXY`:

```go
os.Setenv("HTTP_PROXY", "http://proxy_name:proxy_port")
```

## Configuration of Server URL

Default configuration comes with `Servers` field that contains server objects as defined in the OpenAPI specification.

### Select Server Configuration

For using other server than the one defined on index 0 set context value `ldapi.ContextServerIndex` of type `int`.

```go
ctx := context.WithValue(context.Background(), ldapi.ContextServerIndex, 1)
```

### Templated Server URL

Templated server URL is formatted using default variables from configuration or from context value `ldapi.ContextServerVariables` of type `map[string]string`.

```go
ctx := context.WithValue(context.Background(), ldapi.ContextServerVariables, map[string]string{
	"basePath": "v2",
})
```

Note, enum values are always validated and all unused variables are silently ignored.

### URLs Configuration per Operation

Each operation can use different server URL defined using `OperationServers` map in the `Configuration`.
An operation is uniquely identified by `"{classname}Service.{nickname}"` string.
Similar rules for overriding default operation server index and variables applies by using `ldapi.ContextOperationServerIndices` and `ldapi.ContextOperationServerVariables` context maps.

```go
ctx := context.WithValue(context.Background(), ldapi.ContextOperationServerIndices, map[string]int{
	"{classname}Service.{nickname}": 2,
})
ctx = context.WithValue(context.Background(), ldapi.ContextOperationServerVariables, map[string]map[string]string{
	"{classname}Service.{nickname}": {
		"port": "8443",
	},
})
```

## Documentation for API Endpoints

All URIs are relative to *https://app.launchdarkly.com*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AccessTokensApi* | [**DeleteToken**](docs/AccessTokensApi.md#deletetoken) | **Delete** /api/v2/tokens/{id} | Delete access token
*AccessTokensApi* | [**GetToken**](docs/AccessTokensApi.md#gettoken) | **Get** /api/v2/tokens/{id} | Get access token
*AccessTokensApi* | [**GetTokens**](docs/AccessTokensApi.md#gettokens) | **Get** /api/v2/tokens | List access tokens
*AccessTokensApi* | [**PatchToken**](docs/AccessTokensApi.md#patchtoken) | **Patch** /api/v2/tokens/{id} | Patch access token
*AccessTokensApi* | [**PostToken**](docs/AccessTokensApi.md#posttoken) | **Post** /api/v2/tokens | Create access token
*AccessTokensApi* | [**ResetToken**](docs/AccessTokensApi.md#resettoken) | **Post** /api/v2/tokens/{id}/reset | Reset access token (legacy)
*AccountMembersApi* | [**DeleteMember**](docs/AccountMembersApi.md#deletemember) | **Delete** /api/v2/members/{id} | Delete account member
*AccountMembersApi* | [**GetMember**](docs/AccountMembersApi.md#getmember) | **Get** /api/v2/members/{id} | Get account member
*AccountMembersApi* | [**GetMembers**](docs/AccountMembersApi.md#getmembers) | **Get** /api/v2/members | List account members
*AccountMembersApi* | [**PatchMember**](docs/AccountMembersApi.md#patchmember) | **Patch** /api/v2/members/{id} | Modify an account member
*AccountMembersApi* | [**PatchMembers**](docs/AccountMembersApi.md#patchmembers) | **Patch** /api/v2/members | Modify account members
*AccountMembersApi* | [**PostMemberTeams**](docs/AccountMembersApi.md#postmemberteams) | **Post** /api/v2/members/{id}/teams | Add a member to teams
*AccountMembersApi* | [**PostMembers**](docs/AccountMembersApi.md#postmembers) | **Post** /api/v2/members | Invite new members
*AccountUsageBetaApi* | [**GetAIRunsUsage**](docs/AccountUsageBetaApi.md#getairunsusage) | **Get** /api/v2/usage/ai-runs | Get AI runs usage
*AccountUsageBetaApi* | [**GetContextsClientsideUsage**](docs/AccountUsageBetaApi.md#getcontextsclientsideusage) | **Get** /api/v2/usage/clientside-contexts | Get contexts clientside usage
*AccountUsageBetaApi* | [**GetContextsServersideUsage**](docs/AccountUsageBetaApi.md#getcontextsserversideusage) | **Get** /api/v2/usage/serverside-contexts | Get contexts serverside usage
*AccountUsageBetaApi* | [**GetContextsTotalUsage**](docs/AccountUsageBetaApi.md#getcontextstotalusage) | **Get** /api/v2/usage/total-contexts | Get contexts total usage
*AccountUsageBetaApi* | [**GetDataExportEventsUsage**](docs/AccountUsageBetaApi.md#getdataexporteventsusage) | **Get** /api/v2/usage/data-export-events | Get data export events usage
*AccountUsageBetaApi* | [**GetDataExportProjectRanking**](docs/AccountUsageBetaApi.md#getdataexportprojectranking) | **Get** /api/v2/usage/data-export-events/projects/ranking | Rank Streaming usage by project
*AccountUsageBetaApi* | [**GetEvaluationsUsage**](docs/AccountUsageBetaApi.md#getevaluationsusage) | **Get** /api/v2/usage/evaluations/{projectKey}/{environmentKey}/{featureFlagKey} | Get evaluations usage
*AccountUsageBetaApi* | [**GetEventsUsage**](docs/AccountUsageBetaApi.md#geteventsusage) | **Get** /api/v2/usage/events/{type} | Get events usage
*AccountUsageBetaApi* | [**GetExperimentationEventsUsage**](docs/AccountUsageBetaApi.md#getexperimentationeventsusage) | **Get** /api/v2/usage/experimentation-events | Get experimentation events usage
*AccountUsageBetaApi* | [**GetExperimentationKeysUsage**](docs/AccountUsageBetaApi.md#getexperimentationkeysusage) | **Get** /api/v2/usage/experimentation-keys | Get experimentation keys usage
*AccountUsageBetaApi* | [**GetMAUClientsideUsage**](docs/AccountUsageBetaApi.md#getmauclientsideusage) | **Get** /api/v2/usage/clientside-mau | Get MAU clientside usage
*AccountUsageBetaApi* | [**GetMAUTotalUsage**](docs/AccountUsageBetaApi.md#getmautotalusage) | **Get** /api/v2/usage/total-mau | Get MAU total usage
*AccountUsageBetaApi* | [**GetMauSdksByType**](docs/AccountUsageBetaApi.md#getmausdksbytype) | **Get** /api/v2/usage/mau/sdks | Get MAU SDKs by type
*AccountUsageBetaApi* | [**GetMauUsage**](docs/AccountUsageBetaApi.md#getmauusage) | **Get** /api/v2/usage/mau | Get MAU usage
*AccountUsageBetaApi* | [**GetMauUsageByCategory**](docs/AccountUsageBetaApi.md#getmauusagebycategory) | **Get** /api/v2/usage/mau/bycategory | Get MAU usage by category
*AccountUsageBetaApi* | [**GetObservabilityErrorsUsage**](docs/AccountUsageBetaApi.md#getobservabilityerrorsusage) | **Get** /api/v2/usage/observability/errors | Get observability errors usage
*AccountUsageBetaApi* | [**GetObservabilityLogsUsage**](docs/AccountUsageBetaApi.md#getobservabilitylogsusage) | **Get** /api/v2/usage/observability/logs | Get observability logs usage
*AccountUsageBetaApi* | [**GetObservabilityMetricsUsage**](docs/AccountUsageBetaApi.md#getobservabilitymetricsusage) | **Get** /api/v2/usage/observability/metrics | Get observability metrics usage
*AccountUsageBetaApi* | [**GetObservabilitySessionsUsage**](docs/AccountUsageBetaApi.md#getobservabilitysessionsusage) | **Get** /api/v2/usage/observability/sessions | Get observability sessions usage
*AccountUsageBetaApi* | [**GetObservabilityTracesUsage**](docs/AccountUsageBetaApi.md#getobservabilitytracesusage) | **Get** /api/v2/usage/observability/traces | Get observability traces usage
*AccountUsageBetaApi* | [**GetSdkAllVersions**](docs/AccountUsageBetaApi.md#getsdkallversions) | **Get** /api/v2/usage/sdk-versions/all | Get usage details for all SDK versions
*AccountUsageBetaApi* | [**GetSdkVersionsDetails**](docs/AccountUsageBetaApi.md#getsdkversionsdetails) | **Get** /api/v2/usage/sdk-versions/details | Get SDK versions usage details
*AccountUsageBetaApi* | [**GetServiceConnectionsUsage**](docs/AccountUsageBetaApi.md#getserviceconnectionsusage) | **Get** /api/v2/usage/service-connections | Get service connections usage
*AccountUsageBetaApi* | [**GetStreamUsage**](docs/AccountUsageBetaApi.md#getstreamusage) | **Get** /api/v2/usage/streams/{source} | Get stream usage
*AccountUsageBetaApi* | [**GetStreamUsageBySdkVersion**](docs/AccountUsageBetaApi.md#getstreamusagebysdkversion) | **Get** /api/v2/usage/streams/{source}/bysdkversion | Get stream usage by SDK version
*AccountUsageBetaApi* | [**GetStreamUsageSdkversion**](docs/AccountUsageBetaApi.md#getstreamusagesdkversion) | **Get** /api/v2/usage/streams/{source}/sdkversions | Get stream usage SDK versions
*AccountUsageBetaApi* | [**GetVegaAIUsage**](docs/AccountUsageBetaApi.md#getvegaaiusage) | **Get** /api/v2/usage/vega-ai | Get Vega AI usage
*AccountUsageBetaApi* | [**GetWarehouseExportUsage**](docs/AccountUsageBetaApi.md#getwarehouseexportusage) | **Get** /api/v2/usage/warehouse-export | Get warehouse Data Export usage
*AdaptiveTriggersApi* | [**DeleteAdaptiveTrigger**](docs/AdaptiveTriggersApi.md#deleteadaptivetrigger) | **Delete** /api/v2/projects/{projectKey}/environments/{environmentKey}/adaptive-triggers/{triggerID} | Delete an adaptive trigger
*AdaptiveTriggersApi* | [**GetAdaptiveTrigger**](docs/AdaptiveTriggersApi.md#getadaptivetrigger) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/adaptive-triggers/{triggerID} | Get an adaptive trigger
*AdaptiveTriggersApi* | [**ListAdaptiveTriggers**](docs/AdaptiveTriggersApi.md#listadaptivetriggers) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/adaptive-triggers | List adaptive triggers
*AdaptiveTriggersApi* | [**PatchAdaptiveTrigger**](docs/AdaptiveTriggersApi.md#patchadaptivetrigger) | **Patch** /api/v2/projects/{projectKey}/environments/{environmentKey}/adaptive-triggers/{triggerID} | Update an adaptive trigger
*AdaptiveTriggersApi* | [**PostAdaptiveTrigger**](docs/AdaptiveTriggersApi.md#postadaptivetrigger) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/adaptive-triggers | Create an adaptive trigger
*AdaptiveTriggersApi* | [**PostDisableAdaptiveTrigger**](docs/AdaptiveTriggersApi.md#postdisableadaptivetrigger) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/adaptive-triggers/{triggerID}/disable | Disable an adaptive trigger
*AdaptiveTriggersApi* | [**PostEnableAdaptiveTrigger**](docs/AdaptiveTriggersApi.md#postenableadaptivetrigger) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/adaptive-triggers/{triggerID}/enable | Enable an adaptive trigger
*AgentControlApi* | [**DeleteAIConfig**](docs/AgentControlApi.md#deleteaiconfig) | **Delete** /api/v2/projects/{projectKey}/ai-configs/{configKey} | Delete agent config
*AgentControlApi* | [**DeleteAIConfigVariation**](docs/AgentControlApi.md#deleteaiconfigvariation) | **Delete** /api/v2/projects/{projectKey}/ai-configs/{configKey}/variations/{variationKey} | Delete agent config variation
*AgentControlApi* | [**DeleteAITool**](docs/AgentControlApi.md#deleteaitool) | **Delete** /api/v2/projects/{projectKey}/ai-tools/{toolKey} | Delete AI tool
*AgentControlApi* | [**DeleteAgentGraph**](docs/AgentControlApi.md#deleteagentgraph) | **Delete** /api/v2/projects/{projectKey}/agent-graphs/{graphKey} | Delete agent graph
*AgentControlApi* | [**DeleteAgentOptimization**](docs/AgentControlApi.md#deleteagentoptimization) | **Delete** /api/v2/projects/{projectKey}/agent-optimizations/{optimizationKey} | Delete an agent optimization
*AgentControlApi* | [**DeleteAgentOptimizationRun**](docs/AgentControlApi.md#deleteagentoptimizationrun) | **Delete** /api/v2/projects/{projectKey}/agent-optimizations/{optimizationKey}/runs/{runId} | Delete an agent optimization run
*AgentControlApi* | [**DeleteAgentSkill**](docs/AgentControlApi.md#deleteagentskill) | **Delete** /api/v2/projects/{projectKey}/ai-configs/skills/{skillKey} | Delete an agent skill
*AgentControlApi* | [**DeleteModelConfig**](docs/AgentControlApi.md#deletemodelconfig) | **Delete** /api/v2/projects/{projectKey}/ai-configs/model-configs/{modelConfigKey} | Delete an AI model config
*AgentControlApi* | [**DeletePromptSnippet**](docs/AgentControlApi.md#deletepromptsnippet) | **Delete** /api/v2/projects/{projectKey}/ai-configs/prompt-snippets/{snippetKey} | Delete a prompt snippet
*AgentControlApi* | [**DeleteRestrictedModels**](docs/AgentControlApi.md#deleterestrictedmodels) | **Delete** /api/v2/projects/{projectKey}/ai-configs/model-configs/restricted | Remove AI models from the restricted list
*AgentControlApi* | [**GetAIConfig**](docs/AgentControlApi.md#getaiconfig) | **Get** /api/v2/projects/{projectKey}/ai-configs/{configKey} | Get agent config
*AgentControlApi* | [**GetAIConfigMetrics**](docs/AgentControlApi.md#getaiconfigmetrics) | **Get** /api/v2/projects/{projectKey}/ai-configs/{configKey}/metrics | Get agent config metrics
*AgentControlApi* | [**GetAIConfigMetricsByVariation**](docs/AgentControlApi.md#getaiconfigmetricsbyvariation) | **Get** /api/v2/projects/{projectKey}/ai-configs/{configKey}/metrics-by-variation | Get agent config metrics by variation
*AgentControlApi* | [**GetAIConfigQuickStats**](docs/AgentControlApi.md#getaiconfigquickstats) | **Get** /api/v2/projects/{projectKey}/ai-configs/quick-stats | Get agent config quick stats
*AgentControlApi* | [**GetAIConfigTargeting**](docs/AgentControlApi.md#getaiconfigtargeting) | **Get** /api/v2/projects/{projectKey}/ai-configs/{configKey}/targeting | Show an agent config&#39;s targeting
*AgentControlApi* | [**GetAIConfigVariation**](docs/AgentControlApi.md#getaiconfigvariation) | **Get** /api/v2/projects/{projectKey}/ai-configs/{configKey}/variations/{variationKey} | Get agent config variation
*AgentControlApi* | [**GetAIConfigs**](docs/AgentControlApi.md#getaiconfigs) | **Get** /api/v2/projects/{projectKey}/ai-configs | List agent configs
*AgentControlApi* | [**GetAITool**](docs/AgentControlApi.md#getaitool) | **Get** /api/v2/projects/{projectKey}/ai-tools/{toolKey} | Get AI tool
*AgentControlApi* | [**GetAgentGraph**](docs/AgentControlApi.md#getagentgraph) | **Get** /api/v2/projects/{projectKey}/agent-graphs/{graphKey} | Get agent graph
*AgentControlApi* | [**GetAgentOptimization**](docs/AgentControlApi.md#getagentoptimization) | **Get** /api/v2/projects/{projectKey}/agent-optimizations/{optimizationKey} | Get an agent optimization
*AgentControlApi* | [**GetAgentSkill**](docs/AgentControlApi.md#getagentskill) | **Get** /api/v2/projects/{projectKey}/ai-configs/skills/{skillKey} | Get an agent skill
*AgentControlApi* | [**GetModelConfig**](docs/AgentControlApi.md#getmodelconfig) | **Get** /api/v2/projects/{projectKey}/ai-configs/model-configs/{modelConfigKey} | Get AI model config
*AgentControlApi* | [**GetPromptSnippet**](docs/AgentControlApi.md#getpromptsnippet) | **Get** /api/v2/projects/{projectKey}/ai-configs/prompt-snippets/{snippetKey} | Get a prompt snippet
*AgentControlApi* | [**ListAIToolReferences**](docs/AgentControlApi.md#listaitoolreferences) | **Get** /api/v2/projects/{projectKey}/ai-tools/{toolKey}/references | List AI tool references
*AgentControlApi* | [**ListAIToolVersions**](docs/AgentControlApi.md#listaitoolversions) | **Get** /api/v2/projects/{projectKey}/ai-tools/{toolKey}/versions | List AI tool versions
*AgentControlApi* | [**ListAITools**](docs/AgentControlApi.md#listaitools) | **Get** /api/v2/projects/{projectKey}/ai-tools | List AI tools
*AgentControlApi* | [**ListAgentGraphs**](docs/AgentControlApi.md#listagentgraphs) | **Get** /api/v2/projects/{projectKey}/agent-graphs | List agent graphs
*AgentControlApi* | [**ListAgentOptimizationResults**](docs/AgentControlApi.md#listagentoptimizationresults) | **Get** /api/v2/projects/{projectKey}/agent-optimizations/{optimizationKey}/results | List latest agent optimization result per run
*AgentControlApi* | [**ListAgentOptimizationResultsByRunId**](docs/AgentControlApi.md#listagentoptimizationresultsbyrunid) | **Get** /api/v2/projects/{projectKey}/agent-optimizations/{optimizationKey}/runs/{runId}/results | List agent optimization results for a run
*AgentControlApi* | [**ListAgentOptimizationRuns**](docs/AgentControlApi.md#listagentoptimizationruns) | **Get** /api/v2/projects/{projectKey}/agent-optimizations/{optimizationKey}/runs | List agent optimization runs
*AgentControlApi* | [**ListAgentOptimizations**](docs/AgentControlApi.md#listagentoptimizations) | **Get** /api/v2/projects/{projectKey}/agent-optimizations | List agent optimizations
*AgentControlApi* | [**ListAgentSkillReferences**](docs/AgentControlApi.md#listagentskillreferences) | **Get** /api/v2/projects/{projectKey}/ai-configs/skills/{skillKey}/references | List agent skill references
*AgentControlApi* | [**ListAgentSkillVersions**](docs/AgentControlApi.md#listagentskillversions) | **Get** /api/v2/projects/{projectKey}/ai-configs/skills/{skillKey}/versions | List agent skill versions
*AgentControlApi* | [**ListAgentSkills**](docs/AgentControlApi.md#listagentskills) | **Get** /api/v2/projects/{projectKey}/ai-configs/skills | List agent skills
*AgentControlApi* | [**ListAllAgentOptimizationResults**](docs/AgentControlApi.md#listallagentoptimizationresults) | **Get** /api/v2/projects/{projectKey}/agent-optimizations/{optimizationKey}/all-results | List all agent optimization results across versions
*AgentControlApi* | [**ListModelConfigVersions**](docs/AgentControlApi.md#listmodelconfigversions) | **Get** /api/v2/projects/{projectKey}/ai-configs/model-configs/{modelConfigKey}/versions | List AI model config versions
*AgentControlApi* | [**ListModelConfigs**](docs/AgentControlApi.md#listmodelconfigs) | **Get** /api/v2/projects/{projectKey}/ai-configs/model-configs | List AI model configs
*AgentControlApi* | [**ListPromptSnippetReferences**](docs/AgentControlApi.md#listpromptsnippetreferences) | **Get** /api/v2/projects/{projectKey}/ai-configs/prompt-snippets/{snippetKey}/references | List prompt snippet references
*AgentControlApi* | [**ListPromptSnippetVersions**](docs/AgentControlApi.md#listpromptsnippetversions) | **Get** /api/v2/projects/{projectKey}/ai-configs/prompt-snippets/{snippetKey}/versions | List prompt snippet versions
*AgentControlApi* | [**ListPromptSnippets**](docs/AgentControlApi.md#listpromptsnippets) | **Get** /api/v2/projects/{projectKey}/ai-configs/prompt-snippets | List prompt snippets
*AgentControlApi* | [**PatchAIConfig**](docs/AgentControlApi.md#patchaiconfig) | **Patch** /api/v2/projects/{projectKey}/ai-configs/{configKey} | Update agent config
*AgentControlApi* | [**PatchAIConfigTargeting**](docs/AgentControlApi.md#patchaiconfigtargeting) | **Patch** /api/v2/projects/{projectKey}/ai-configs/{configKey}/targeting | Update agent config targeting
*AgentControlApi* | [**PatchAIConfigVariation**](docs/AgentControlApi.md#patchaiconfigvariation) | **Patch** /api/v2/projects/{projectKey}/ai-configs/{configKey}/variations/{variationKey} | Update agent config variation
*AgentControlApi* | [**PatchAITool**](docs/AgentControlApi.md#patchaitool) | **Patch** /api/v2/projects/{projectKey}/ai-tools/{toolKey} | Update AI tool
*AgentControlApi* | [**PatchAgentGraph**](docs/AgentControlApi.md#patchagentgraph) | **Patch** /api/v2/projects/{projectKey}/agent-graphs/{graphKey} | Update agent graph
*AgentControlApi* | [**PatchAgentOptimization**](docs/AgentControlApi.md#patchagentoptimization) | **Patch** /api/v2/projects/{projectKey}/agent-optimizations/{optimizationKey} | Update an agent optimization
*AgentControlApi* | [**PatchAgentOptimizationResult**](docs/AgentControlApi.md#patchagentoptimizationresult) | **Patch** /api/v2/projects/{projectKey}/agent-optimizations/{optimizationKey}/results/{resultId} | Update an agent optimization result
*AgentControlApi* | [**PatchAgentSkill**](docs/AgentControlApi.md#patchagentskill) | **Patch** /api/v2/projects/{projectKey}/ai-configs/skills/{skillKey} | Update an agent skill
*AgentControlApi* | [**PatchModelConfig**](docs/AgentControlApi.md#patchmodelconfig) | **Patch** /api/v2/projects/{projectKey}/ai-configs/model-configs/{modelConfigKey} | Update an AI model config
*AgentControlApi* | [**PatchPromptSnippet**](docs/AgentControlApi.md#patchpromptsnippet) | **Patch** /api/v2/projects/{projectKey}/ai-configs/prompt-snippets/{snippetKey} | Update a prompt snippet
*AgentControlApi* | [**PostAIConfig**](docs/AgentControlApi.md#postaiconfig) | **Post** /api/v2/projects/{projectKey}/ai-configs | Create new agent config
*AgentControlApi* | [**PostAIConfigVariation**](docs/AgentControlApi.md#postaiconfigvariation) | **Post** /api/v2/projects/{projectKey}/ai-configs/{configKey}/variations | Create agent config variation
*AgentControlApi* | [**PostAITool**](docs/AgentControlApi.md#postaitool) | **Post** /api/v2/projects/{projectKey}/ai-tools | Create an AI tool
*AgentControlApi* | [**PostAgentGraph**](docs/AgentControlApi.md#postagentgraph) | **Post** /api/v2/projects/{projectKey}/agent-graphs | Create new agent graph
*AgentControlApi* | [**PostAgentOptimization**](docs/AgentControlApi.md#postagentoptimization) | **Post** /api/v2/projects/{projectKey}/agent-optimizations | Create agent optimization
*AgentControlApi* | [**PostAgentOptimizationResult**](docs/AgentControlApi.md#postagentoptimizationresult) | **Post** /api/v2/projects/{projectKey}/agent-optimizations/{optimizationKey}/results | Create agent optimization result
*AgentControlApi* | [**PostAgentSkill**](docs/AgentControlApi.md#postagentskill) | **Post** /api/v2/projects/{projectKey}/ai-configs/skills | Create an agent skill
*AgentControlApi* | [**PostModelConfig**](docs/AgentControlApi.md#postmodelconfig) | **Post** /api/v2/projects/{projectKey}/ai-configs/model-configs | Create an AI model config
*AgentControlApi* | [**PostPromptSnippet**](docs/AgentControlApi.md#postpromptsnippet) | **Post** /api/v2/projects/{projectKey}/ai-configs/prompt-snippets | Create a prompt snippet
*AgentControlApi* | [**PostRestrictedModels**](docs/AgentControlApi.md#postrestrictedmodels) | **Post** /api/v2/projects/{projectKey}/ai-configs/model-configs/restricted | Add AI models to the restricted list
*AgentControlApi* | [**PublicExportEvaluationRunResults**](docs/AgentControlApi.md#publicexportevaluationrunresults) | **Get** /api/v2/projects/{projKey}/evaluations/{evaluationId}/runs/{runId}/export | Export evaluation run results
*AnnouncementsApi* | [**CreateAnnouncementPublic**](docs/AnnouncementsApi.md#createannouncementpublic) | **Post** /api/v2/announcements | Create an announcement
*AnnouncementsApi* | [**DeleteAnnouncementPublic**](docs/AnnouncementsApi.md#deleteannouncementpublic) | **Delete** /api/v2/announcements/{announcementId} | Delete an announcement
*AnnouncementsApi* | [**GetAnnouncementsPublic**](docs/AnnouncementsApi.md#getannouncementspublic) | **Get** /api/v2/announcements | Get announcements
*AnnouncementsApi* | [**UpdateAnnouncementPublic**](docs/AnnouncementsApi.md#updateannouncementpublic) | **Patch** /api/v2/announcements/{announcementId} | Update an announcement
*ApplicationsBetaApi* | [**DeleteApplication**](docs/ApplicationsBetaApi.md#deleteapplication) | **Delete** /api/v2/applications/{applicationKey} | Delete application
*ApplicationsBetaApi* | [**DeleteApplicationVersion**](docs/ApplicationsBetaApi.md#deleteapplicationversion) | **Delete** /api/v2/applications/{applicationKey}/versions/{versionKey} | Delete application version
*ApplicationsBetaApi* | [**GetApplication**](docs/ApplicationsBetaApi.md#getapplication) | **Get** /api/v2/applications/{applicationKey} | Get application by key
*ApplicationsBetaApi* | [**GetApplicationVersions**](docs/ApplicationsBetaApi.md#getapplicationversions) | **Get** /api/v2/applications/{applicationKey}/versions | Get application versions by application key
*ApplicationsBetaApi* | [**GetApplications**](docs/ApplicationsBetaApi.md#getapplications) | **Get** /api/v2/applications | Get applications
*ApplicationsBetaApi* | [**PatchApplication**](docs/ApplicationsBetaApi.md#patchapplication) | **Patch** /api/v2/applications/{applicationKey} | Update application
*ApplicationsBetaApi* | [**PatchApplicationVersion**](docs/ApplicationsBetaApi.md#patchapplicationversion) | **Patch** /api/v2/applications/{applicationKey}/versions/{versionKey} | Update application version
*ApprovalsApi* | [**DeleteApprovalRequest**](docs/ApprovalsApi.md#deleteapprovalrequest) | **Delete** /api/v2/approval-requests/{id} | Delete approval request
*ApprovalsApi* | [**DeleteApprovalRequestForFlag**](docs/ApprovalsApi.md#deleteapprovalrequestforflag) | **Delete** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/approval-requests/{id} | Delete approval request for a flag
*ApprovalsApi* | [**GetApprovalForFlag**](docs/ApprovalsApi.md#getapprovalforflag) | **Get** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/approval-requests/{id} | Get approval request for a flag
*ApprovalsApi* | [**GetApprovalRequest**](docs/ApprovalsApi.md#getapprovalrequest) | **Get** /api/v2/approval-requests/{id} | Get approval request
*ApprovalsApi* | [**GetApprovalRequests**](docs/ApprovalsApi.md#getapprovalrequests) | **Get** /api/v2/approval-requests | List approval requests
*ApprovalsApi* | [**GetApprovalsForFlag**](docs/ApprovalsApi.md#getapprovalsforflag) | **Get** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/approval-requests | List approval requests for a flag
*ApprovalsApi* | [**PostApprovalRequest**](docs/ApprovalsApi.md#postapprovalrequest) | **Post** /api/v2/approval-requests | Create approval request
*ApprovalsApi* | [**PostApprovalRequestApply**](docs/ApprovalsApi.md#postapprovalrequestapply) | **Post** /api/v2/approval-requests/{id}/apply | Apply approval request
*ApprovalsApi* | [**PostApprovalRequestApplyForFlag**](docs/ApprovalsApi.md#postapprovalrequestapplyforflag) | **Post** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/approval-requests/{id}/apply | Apply approval request for a flag
*ApprovalsApi* | [**PostApprovalRequestForFlag**](docs/ApprovalsApi.md#postapprovalrequestforflag) | **Post** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/approval-requests | Create approval request for a flag
*ApprovalsApi* | [**PostApprovalRequestReview**](docs/ApprovalsApi.md#postapprovalrequestreview) | **Post** /api/v2/approval-requests/{id}/reviews | Review approval request
*ApprovalsApi* | [**PostApprovalRequestReviewForFlag**](docs/ApprovalsApi.md#postapprovalrequestreviewforflag) | **Post** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/approval-requests/{id}/reviews | Review approval request for a flag
*ApprovalsApi* | [**PostFlagCopyConfigApprovalRequest**](docs/ApprovalsApi.md#postflagcopyconfigapprovalrequest) | **Post** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/approval-requests-flag-copy | Create approval request to copy flag configurations across environments
*ApprovalsBetaApi* | [**GetApprovalRequestSettings**](docs/ApprovalsBetaApi.md#getapprovalrequestsettings) | **Get** /api/v2/approval-requests/projects/{projectKey}/settings | Get approval request settings
*ApprovalsBetaApi* | [**PatchApprovalRequest**](docs/ApprovalsBetaApi.md#patchapprovalrequest) | **Patch** /api/v2/approval-requests/{id} | Update approval request
*ApprovalsBetaApi* | [**PatchApprovalRequestSettings**](docs/ApprovalsBetaApi.md#patchapprovalrequestsettings) | **Patch** /api/v2/approval-requests/projects/{projectKey}/settings | Update approval request settings
*ApprovalsBetaApi* | [**PatchFlagConfigApprovalRequest**](docs/ApprovalsBetaApi.md#patchflagconfigapprovalrequest) | **Patch** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/approval-requests/{id} | Update flag approval request
*AuditLogApi* | [**GetAuditLogEntries**](docs/AuditLogApi.md#getauditlogentries) | **Get** /api/v2/auditlog | List audit log entries
*AuditLogApi* | [**GetAuditLogEntry**](docs/AuditLogApi.md#getauditlogentry) | **Get** /api/v2/auditlog/{id} | Get audit log entry
*AuditLogApi* | [**PostAuditLogEntries**](docs/AuditLogApi.md#postauditlogentries) | **Post** /api/v2/auditlog | Search audit log entries
*AuditLogApi* | [**PostAuditLogEntryCounts**](docs/AuditLogApi.md#postauditlogentrycounts) | **Post** /api/v2/auditlog/counts | Get audit log entry counts
*CodeReferencesApi* | [**DeleteBranches**](docs/CodeReferencesApi.md#deletebranches) | **Post** /api/v2/code-refs/repositories/{repo}/branch-delete-tasks | Delete branches
*CodeReferencesApi* | [**DeleteRepository**](docs/CodeReferencesApi.md#deleterepository) | **Delete** /api/v2/code-refs/repositories/{repo} | Delete repository
*CodeReferencesApi* | [**GetBranch**](docs/CodeReferencesApi.md#getbranch) | **Get** /api/v2/code-refs/repositories/{repo}/branches/{branch} | Get branch
*CodeReferencesApi* | [**GetBranches**](docs/CodeReferencesApi.md#getbranches) | **Get** /api/v2/code-refs/repositories/{repo}/branches | List branches
*CodeReferencesApi* | [**GetExtinctions**](docs/CodeReferencesApi.md#getextinctions) | **Get** /api/v2/code-refs/extinctions | List extinctions
*CodeReferencesApi* | [**GetRepositories**](docs/CodeReferencesApi.md#getrepositories) | **Get** /api/v2/code-refs/repositories | List repositories
*CodeReferencesApi* | [**GetRepository**](docs/CodeReferencesApi.md#getrepository) | **Get** /api/v2/code-refs/repositories/{repo} | Get repository
*CodeReferencesApi* | [**GetRootStatistic**](docs/CodeReferencesApi.md#getrootstatistic) | **Get** /api/v2/code-refs/statistics | Get links to code reference repositories for each project
*CodeReferencesApi* | [**GetStatistics**](docs/CodeReferencesApi.md#getstatistics) | **Get** /api/v2/code-refs/statistics/{projectKey} | Get code references statistics for flags
*CodeReferencesApi* | [**PatchRepository**](docs/CodeReferencesApi.md#patchrepository) | **Patch** /api/v2/code-refs/repositories/{repo} | Update repository
*CodeReferencesApi* | [**PostExtinction**](docs/CodeReferencesApi.md#postextinction) | **Post** /api/v2/code-refs/repositories/{repo}/branches/{branch}/extinction-events | Create extinction
*CodeReferencesApi* | [**PostRepository**](docs/CodeReferencesApi.md#postrepository) | **Post** /api/v2/code-refs/repositories | Create repository
*CodeReferencesApi* | [**PutBranch**](docs/CodeReferencesApi.md#putbranch) | **Put** /api/v2/code-refs/repositories/{repo}/branches/{branch} | Upsert branch
*ContextSettingsApi* | [**PutContextFlagSetting**](docs/ContextSettingsApi.md#putcontextflagsetting) | **Put** /api/v2/projects/{projectKey}/environments/{environmentKey}/contexts/{contextKind}/{contextKey}/flags/{featureFlagKey} | Update flag settings for context
*ContextsApi* | [**EvaluateContextInstance**](docs/ContextsApi.md#evaluatecontextinstance) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/flags/evaluate | Evaluate flags for context instance
*ContextsApi* | [**GetContextAttributeNames**](docs/ContextsApi.md#getcontextattributenames) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/context-attributes | Get context attribute names
*ContextsApi* | [**GetContextAttributeValues**](docs/ContextsApi.md#getcontextattributevalues) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/context-attributes/{attributeName} | Get context attribute values
*ContextsApi* | [**GetContextKindsByProjectKey**](docs/ContextsApi.md#getcontextkindsbyprojectkey) | **Get** /api/v2/projects/{projectKey}/context-kinds | Get context kinds
*ContextsApi* | [**GetContexts**](docs/ContextsApi.md#getcontexts) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/contexts/{kind}/{key} | Get contexts
*ContextsApi* | [**PutContextKind**](docs/ContextsApi.md#putcontextkind) | **Put** /api/v2/projects/{projectKey}/context-kinds/{key} | Create or update context kind
*ContextsApi* | [**SearchContexts**](docs/ContextsApi.md#searchcontexts) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/contexts/search | Search for contexts
*ContextsBetaApi* | [**DeleteContext**](docs/ContextsBetaApi.md#deletecontext) | **Delete** /api/v2/projects/{projectKey}/environments/{environmentKey}/contexts/{kind}/{key} | Delete context
*CustomRolesApi* | [**DeleteCustomRole**](docs/CustomRolesApi.md#deletecustomrole) | **Delete** /api/v2/roles/{customRoleKey} | Delete custom role
*CustomRolesApi* | [**GetCustomRole**](docs/CustomRolesApi.md#getcustomrole) | **Get** /api/v2/roles/{customRoleKey} | Get custom role
*CustomRolesApi* | [**GetCustomRoles**](docs/CustomRolesApi.md#getcustomroles) | **Get** /api/v2/roles | List custom roles
*CustomRolesApi* | [**PatchCustomRole**](docs/CustomRolesApi.md#patchcustomrole) | **Patch** /api/v2/roles/{customRoleKey} | Update custom role
*CustomRolesApi* | [**PostCustomRole**](docs/CustomRolesApi.md#postcustomrole) | **Post** /api/v2/roles | Create custom role
*DataExportDestinationsApi* | [**DeleteDestination**](docs/DataExportDestinationsApi.md#deletedestination) | **Delete** /api/v2/destinations/{projectKey}/{environmentKey}/{id} | Delete Data Export destination
*DataExportDestinationsApi* | [**GetDestination**](docs/DataExportDestinationsApi.md#getdestination) | **Get** /api/v2/destinations/{projectKey}/{environmentKey}/{id} | Get destination
*DataExportDestinationsApi* | [**GetDestinations**](docs/DataExportDestinationsApi.md#getdestinations) | **Get** /api/v2/destinations | List destinations
*DataExportDestinationsApi* | [**PatchDestination**](docs/DataExportDestinationsApi.md#patchdestination) | **Patch** /api/v2/destinations/{projectKey}/{environmentKey}/{id} | Update Data Export destination
*DataExportDestinationsApi* | [**PostCompleteWarehouseDestinationSetup**](docs/DataExportDestinationsApi.md#postcompletewarehousedestinationsetup) | **Post** /api/v2/destinations/projects/{projKey}/environments/{envKey}/kinds/{kind}/complete-setup | Complete warehouse destination setup
*DataExportDestinationsApi* | [**PostDestination**](docs/DataExportDestinationsApi.md#postdestination) | **Post** /api/v2/destinations/{projectKey}/{environmentKey} | Create Data Export destination
*DataExportDestinationsApi* | [**PostGenerateProjectEnvWarehouseDestinationKeyPair**](docs/DataExportDestinationsApi.md#postgenerateprojectenvwarehousedestinationkeypair) | **Post** /api/v2/destinations/projects/{projKey}/environments/{envKey}/generate-warehouse-destination-key-pair | Generate Snowflake destination key pair
*DataExportDestinationsApi* | [**PostGenerateTrustPolicy**](docs/DataExportDestinationsApi.md#postgeneratetrustpolicy) | **Post** /api/v2/destinations/projects/{projKey}/environments/{envKey}/generate-trust-policy | Generate trust policy
*DataExportDestinationsApi* | [**PostGenerateWarehouseDestinationKeyPair**](docs/DataExportDestinationsApi.md#postgeneratewarehousedestinationkeypair) | **Post** /api/v2/destinations/generate-warehouse-destination-key-pair | Generate Snowflake destination key pair
*DataExportDestinationsApi* | [**PostGenerateWarehouseDestinationSetupScript**](docs/DataExportDestinationsApi.md#postgeneratewarehousedestinationsetupscript) | **Post** /api/v2/destinations/projects/{projKey}/environments/{envKey}/kinds/{kind}/setup | Generate warehouse destination setup script
*EnvironmentReleasePlansBetaApi* | [**DeleteDefaultEnvironmentReleasePlan**](docs/EnvironmentReleasePlansBetaApi.md#deletedefaultenvironmentreleaseplan) | **Delete** /api/v2/projects/{projectKey}/environments/{environmentKey}/default-release-plan | Clear the default release plan
*EnvironmentReleasePlansBetaApi* | [**DeleteEnvironmentReleasePlan**](docs/EnvironmentReleasePlansBetaApi.md#deleteenvironmentreleaseplan) | **Delete** /api/v2/projects/{projectKey}/environments/{environmentKey}/release-plans/{releasePlanKey} | Delete a release plan
*EnvironmentReleasePlansBetaApi* | [**GetDefaultEnvironmentReleasePlan**](docs/EnvironmentReleasePlansBetaApi.md#getdefaultenvironmentreleaseplan) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/default-release-plan | Get the default release plan
*EnvironmentReleasePlansBetaApi* | [**GetEnvironmentReleasePlan**](docs/EnvironmentReleasePlansBetaApi.md#getenvironmentreleaseplan) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/release-plans/{releasePlanKey} | Get a release plan
*EnvironmentReleasePlansBetaApi* | [**GetEnvironmentReleasePlans**](docs/EnvironmentReleasePlansBetaApi.md#getenvironmentreleaseplans) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/release-plans | List release plans
*EnvironmentReleasePlansBetaApi* | [**PostEnvironmentReleasePlan**](docs/EnvironmentReleasePlansBetaApi.md#postenvironmentreleaseplan) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/release-plans | Create a release plan
*EnvironmentReleasePlansBetaApi* | [**PutDefaultEnvironmentReleasePlan**](docs/EnvironmentReleasePlansBetaApi.md#putdefaultenvironmentreleaseplan) | **Put** /api/v2/projects/{projectKey}/environments/{environmentKey}/default-release-plan | Set the default release plan
*EnvironmentReleasePlansBetaApi* | [**PutEnvironmentReleasePlan**](docs/EnvironmentReleasePlansBetaApi.md#putenvironmentreleaseplan) | **Put** /api/v2/projects/{projectKey}/environments/{environmentKey}/release-plans/{releasePlanKey} | Update a release plan
*EnvironmentReleasesBetaApi* | [**GetEnvironmentRelease**](docs/EnvironmentReleasesBetaApi.md#getenvironmentrelease) | **Get** /api/v2/projects/{projectKey}/flags/{flagKey}/environments/{environmentKey}/releases/{releaseId} | Get an environment release
*EnvironmentReleasesBetaApi* | [**ListEnvironmentReleases**](docs/EnvironmentReleasesBetaApi.md#listenvironmentreleases) | **Get** /api/v2/projects/{projectKey}/flags/{flagKey}/environments/{environmentKey}/releases | List environment releases
*EnvironmentReleasesBetaApi* | [**StartEnvironmentRelease**](docs/EnvironmentReleasesBetaApi.md#startenvironmentrelease) | **Post** /api/v2/projects/{projectKey}/flags/{flagKey}/environments/{environmentKey}/releases | Start an environment release
*EnvironmentReleasesBetaApi* | [**StopEnvironmentRelease**](docs/EnvironmentReleasesBetaApi.md#stopenvironmentrelease) | **Put** /api/v2/projects/{projectKey}/flags/{flagKey}/environments/{environmentKey}/releases/{releaseId}/stop | Stop an environment release
*EnvironmentsApi* | [**DeleteEnvironment**](docs/EnvironmentsApi.md#deleteenvironment) | **Delete** /api/v2/projects/{projectKey}/environments/{environmentKey} | Delete environment
*EnvironmentsApi* | [**GetEnvironment**](docs/EnvironmentsApi.md#getenvironment) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey} | Get environment
*EnvironmentsApi* | [**GetEnvironmentsByProject**](docs/EnvironmentsApi.md#getenvironmentsbyproject) | **Get** /api/v2/projects/{projectKey}/environments | List environments
*EnvironmentsApi* | [**PatchEnvironment**](docs/EnvironmentsApi.md#patchenvironment) | **Patch** /api/v2/projects/{projectKey}/environments/{environmentKey} | Update environment
*EnvironmentsApi* | [**PostEnvironment**](docs/EnvironmentsApi.md#postenvironment) | **Post** /api/v2/projects/{projectKey}/environments | Create environment
*EnvironmentsApi* | [**ResetEnvironmentMobileKey**](docs/EnvironmentsApi.md#resetenvironmentmobilekey) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/mobileKey | Reset environment mobile SDK key
*EnvironmentsApi* | [**ResetEnvironmentSDKKey**](docs/EnvironmentsApi.md#resetenvironmentsdkkey) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/apiKey | Reset environment SDK key
*ExperimentsApi* | [**CreateExperiment**](docs/ExperimentsApi.md#createexperiment) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/experiments | Create experiment
*ExperimentsApi* | [**CreateIteration**](docs/ExperimentsApi.md#createiteration) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/experiments/{experimentKey}/iterations | Create iteration
*ExperimentsApi* | [**GetExperiment**](docs/ExperimentsApi.md#getexperiment) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/experiments/{experimentKey} | Get experiment
*ExperimentsApi* | [**GetExperimentationSettings**](docs/ExperimentsApi.md#getexperimentationsettings) | **Get** /api/v2/projects/{projectKey}/experimentation-settings | Get experimentation settings
*ExperimentsApi* | [**GetExperiments**](docs/ExperimentsApi.md#getexperiments) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/experiments | Get experiments
*ExperimentsApi* | [**GetExperimentsAnyEnv**](docs/ExperimentsApi.md#getexperimentsanyenv) | **Get** /api/v2/projects/{projectKey}/experiments | Get experiments any environment
*ExperimentsApi* | [**PatchExperiment**](docs/ExperimentsApi.md#patchexperiment) | **Patch** /api/v2/projects/{projectKey}/environments/{environmentKey}/experiments/{experimentKey} | Patch experiment
*ExperimentsApi* | [**PutExperimentationSettings**](docs/ExperimentsApi.md#putexperimentationsettings) | **Put** /api/v2/projects/{projectKey}/experimentation-settings | Update experimentation settings
*FeatureFlagsApi* | [**CopyFeatureFlag**](docs/FeatureFlagsApi.md#copyfeatureflag) | **Post** /api/v2/flags/{projectKey}/{featureFlagKey}/copy | Copy feature flag
*FeatureFlagsApi* | [**DeleteFeatureFlag**](docs/FeatureFlagsApi.md#deletefeatureflag) | **Delete** /api/v2/flags/{projectKey}/{featureFlagKey} | Delete feature flag
*FeatureFlagsApi* | [**GetExpiringContextTargets**](docs/FeatureFlagsApi.md#getexpiringcontexttargets) | **Get** /api/v2/flags/{projectKey}/{featureFlagKey}/expiring-targets/{environmentKey} | Get expiring context targets for feature flag
*FeatureFlagsApi* | [**GetExpiringUserTargets**](docs/FeatureFlagsApi.md#getexpiringusertargets) | **Get** /api/v2/flags/{projectKey}/{featureFlagKey}/expiring-user-targets/{environmentKey} | Get expiring user targets for feature flag
*FeatureFlagsApi* | [**GetFeatureFlag**](docs/FeatureFlagsApi.md#getfeatureflag) | **Get** /api/v2/flags/{projectKey}/{featureFlagKey} | Get feature flag
*FeatureFlagsApi* | [**GetFeatureFlagStatus**](docs/FeatureFlagsApi.md#getfeatureflagstatus) | **Get** /api/v2/flag-statuses/{projectKey}/{environmentKey}/{featureFlagKey} | Get feature flag status
*FeatureFlagsApi* | [**GetFeatureFlagStatusAcrossEnvironments**](docs/FeatureFlagsApi.md#getfeatureflagstatusacrossenvironments) | **Get** /api/v2/flag-status/{projectKey}/{featureFlagKey} | Get flag status across environments
*FeatureFlagsApi* | [**GetFeatureFlagStatuses**](docs/FeatureFlagsApi.md#getfeatureflagstatuses) | **Get** /api/v2/flag-statuses/{projectKey}/{environmentKey} | List feature flag statuses
*FeatureFlagsApi* | [**GetFeatureFlags**](docs/FeatureFlagsApi.md#getfeatureflags) | **Get** /api/v2/flags/{projectKey} | List feature flags
*FeatureFlagsApi* | [**PatchExpiringTargets**](docs/FeatureFlagsApi.md#patchexpiringtargets) | **Patch** /api/v2/flags/{projectKey}/{featureFlagKey}/expiring-targets/{environmentKey} | Update expiring context targets on feature flag
*FeatureFlagsApi* | [**PatchExpiringUserTargets**](docs/FeatureFlagsApi.md#patchexpiringusertargets) | **Patch** /api/v2/flags/{projectKey}/{featureFlagKey}/expiring-user-targets/{environmentKey} | Update expiring user targets on feature flag
*FeatureFlagsApi* | [**PatchFeatureFlag**](docs/FeatureFlagsApi.md#patchfeatureflag) | **Patch** /api/v2/flags/{projectKey}/{featureFlagKey} | Update feature flag
*FeatureFlagsApi* | [**PostFeatureFlag**](docs/FeatureFlagsApi.md#postfeatureflag) | **Post** /api/v2/flags/{projectKey} | Create a feature flag
*FeatureFlagsApi* | [**PostMigrationSafetyIssues**](docs/FeatureFlagsApi.md#postmigrationsafetyissues) | **Post** /api/v2/projects/{projectKey}/flags/{flagKey}/environments/{environmentKey}/migration-safety-issues | Get migration safety issues
*FeatureFlagsBetaApi* | [**GetDependentFlags**](docs/FeatureFlagsBetaApi.md#getdependentflags) | **Get** /api/v2/flags/{projectKey}/{featureFlagKey}/dependent-flags | List dependent feature flags
*FeatureFlagsBetaApi* | [**GetDependentFlagsByEnv**](docs/FeatureFlagsBetaApi.md#getdependentflagsbyenv) | **Get** /api/v2/flags/{projectKey}/{environmentKey}/{featureFlagKey}/dependent-flags | List dependent feature flags by environment
*FlagImportConfigurationsBetaApi* | [**CreateFlagImportConfiguration**](docs/FlagImportConfigurationsBetaApi.md#createflagimportconfiguration) | **Post** /api/v2/integration-capabilities/flag-import/{projectKey}/{integrationKey} | Create a flag import configuration
*FlagImportConfigurationsBetaApi* | [**DeleteFlagImportConfiguration**](docs/FlagImportConfigurationsBetaApi.md#deleteflagimportconfiguration) | **Delete** /api/v2/integration-capabilities/flag-import/{projectKey}/{integrationKey}/{integrationId} | Delete a flag import configuration
*FlagImportConfigurationsBetaApi* | [**GetFlagImportConfiguration**](docs/FlagImportConfigurationsBetaApi.md#getflagimportconfiguration) | **Get** /api/v2/integration-capabilities/flag-import/{projectKey}/{integrationKey}/{integrationId} | Get a single flag import configuration
*FlagImportConfigurationsBetaApi* | [**GetFlagImportConfigurations**](docs/FlagImportConfigurationsBetaApi.md#getflagimportconfigurations) | **Get** /api/v2/integration-capabilities/flag-import | List all flag import configurations
*FlagImportConfigurationsBetaApi* | [**PatchFlagImportConfiguration**](docs/FlagImportConfigurationsBetaApi.md#patchflagimportconfiguration) | **Patch** /api/v2/integration-capabilities/flag-import/{projectKey}/{integrationKey}/{integrationId} | Update a flag import configuration
*FlagImportConfigurationsBetaApi* | [**TriggerFlagImportJob**](docs/FlagImportConfigurationsBetaApi.md#triggerflagimportjob) | **Post** /api/v2/integration-capabilities/flag-import/{projectKey}/{integrationKey}/{integrationId}/trigger | Trigger a single flag import run
*FlagLinksBetaApi* | [**CreateFlagLink**](docs/FlagLinksBetaApi.md#createflaglink) | **Post** /api/v2/flag-links/projects/{projectKey}/flags/{featureFlagKey} | Create flag link
*FlagLinksBetaApi* | [**DeleteFlagLink**](docs/FlagLinksBetaApi.md#deleteflaglink) | **Delete** /api/v2/flag-links/projects/{projectKey}/flags/{featureFlagKey}/{id} | Delete flag link
*FlagLinksBetaApi* | [**GetFlagLinks**](docs/FlagLinksBetaApi.md#getflaglinks) | **Get** /api/v2/flag-links/projects/{projectKey}/flags/{featureFlagKey} | List flag links
*FlagLinksBetaApi* | [**UpdateFlagLink**](docs/FlagLinksBetaApi.md#updateflaglink) | **Patch** /api/v2/flag-links/projects/{projectKey}/flags/{featureFlagKey}/{id} | Update flag link
*FlagReleasePlansBetaApi* | [**CreateFlagReleasePlan**](docs/FlagReleasePlansBetaApi.md#createflagreleaseplan) | **Post** /api/v2/projects/{projectKey}/flag-release-plans | Create a flag release plan for a project
*FlagReleasePlansBetaApi* | [**DeleteFlagReleasePlan**](docs/FlagReleasePlansBetaApi.md#deleteflagreleaseplan) | **Delete** /api/v2/projects/{projectKey}/flag-release-plans/{planKey} | Delete a flag release plan in a project
*FlagReleasePlansBetaApi* | [**GetFlagReleasePlan**](docs/FlagReleasePlansBetaApi.md#getflagreleaseplan) | **Get** /api/v2/projects/{projectKey}/flag-release-plans/{planKey} | Get a flag release plan in a project by plan key
*FlagReleasePlansBetaApi* | [**ListFlagReleasePlans**](docs/FlagReleasePlansBetaApi.md#listflagreleaseplans) | **Get** /api/v2/projects/{projectKey}/flag-release-plans | List a project&#39;s flag release plans
*FlagReleasePlansBetaApi* | [**UpdateFlagReleasePlan**](docs/FlagReleasePlansBetaApi.md#updateflagreleaseplan) | **Put** /api/v2/projects/{projectKey}/flag-release-plans/{planKey} | Replace a flag release plan configuration in a project
*FlagTriggersApi* | [**CreateTriggerWorkflow**](docs/FlagTriggersApi.md#createtriggerworkflow) | **Post** /api/v2/flags/{projectKey}/{featureFlagKey}/triggers/{environmentKey} | Create flag trigger
*FlagTriggersApi* | [**DeleteTriggerWorkflow**](docs/FlagTriggersApi.md#deletetriggerworkflow) | **Delete** /api/v2/flags/{projectKey}/{featureFlagKey}/triggers/{environmentKey}/{id} | Delete flag trigger
*FlagTriggersApi* | [**GetTriggerWorkflowById**](docs/FlagTriggersApi.md#gettriggerworkflowbyid) | **Get** /api/v2/flags/{projectKey}/{featureFlagKey}/triggers/{environmentKey}/{id} | Get flag trigger by ID
*FlagTriggersApi* | [**GetTriggerWorkflows**](docs/FlagTriggersApi.md#gettriggerworkflows) | **Get** /api/v2/flags/{projectKey}/{featureFlagKey}/triggers/{environmentKey} | List flag triggers
*FlagTriggersApi* | [**PatchTriggerWorkflow**](docs/FlagTriggersApi.md#patchtriggerworkflow) | **Patch** /api/v2/flags/{projectKey}/{featureFlagKey}/triggers/{environmentKey}/{id} | Update flag trigger
*FollowFlagsApi* | [**DeleteFlagFollower**](docs/FollowFlagsApi.md#deleteflagfollower) | **Delete** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/followers/{memberId} | Remove a member as a follower of a flag in a project and environment
*FollowFlagsApi* | [**GetFlagFollowers**](docs/FollowFlagsApi.md#getflagfollowers) | **Get** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/followers | Get followers of a flag in a project and environment
*FollowFlagsApi* | [**GetFollowersByProjEnv**](docs/FollowFlagsApi.md#getfollowersbyprojenv) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/followers | Get followers of all flags in a given project and environment
*FollowFlagsApi* | [**PutFlagFollower**](docs/FollowFlagsApi.md#putflagfollower) | **Put** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/followers/{memberId} | Add a member as a follower of a flag in a project and environment
*HoldoutsApi* | [**GetAllHoldouts**](docs/HoldoutsApi.md#getallholdouts) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/holdouts | Get all holdouts
*HoldoutsApi* | [**GetHoldout**](docs/HoldoutsApi.md#getholdout) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/holdouts/{holdoutKey} | Get holdout
*HoldoutsApi* | [**GetHoldoutById**](docs/HoldoutsApi.md#getholdoutbyid) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/holdouts/id/{holdoutId} | Get Holdout by Id
*HoldoutsApi* | [**PatchHoldout**](docs/HoldoutsApi.md#patchholdout) | **Patch** /api/v2/projects/{projectKey}/environments/{environmentKey}/holdouts/{holdoutKey} | Patch holdout
*HoldoutsApi* | [**PostHoldout**](docs/HoldoutsApi.md#postholdout) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/holdouts | Create holdout
*IPAllowlistBetaApi* | [**CreateIpAllowlistEntry**](docs/IPAllowlistBetaApi.md#createipallowlistentry) | **Post** /api/v2/account/ip-allowlist | Create IP Allowlist Entry
*IPAllowlistBetaApi* | [**DeleteIpAllowlistEntry**](docs/IPAllowlistBetaApi.md#deleteipallowlistentry) | **Delete** /api/v2/account/ip-allowlist/{id} | Delete IP Allowlist Entry
*IPAllowlistBetaApi* | [**GetIpAllowlist**](docs/IPAllowlistBetaApi.md#getipallowlist) | **Get** /api/v2/account/ip-allowlist | Get IP Allowlist
*IPAllowlistBetaApi* | [**PatchIpAllowlistConfig**](docs/IPAllowlistBetaApi.md#patchipallowlistconfig) | **Patch** /api/v2/account/ip-allowlist | Update IP Allowlist Configuration
*IPAllowlistBetaApi* | [**PatchIpAllowlistEntry**](docs/IPAllowlistBetaApi.md#patchipallowlistentry) | **Patch** /api/v2/account/ip-allowlist/{id} | Update IP Allowlist Entry Description
*InsightsChartsBetaApi* | [**GetDeploymentFrequencyChart**](docs/InsightsChartsBetaApi.md#getdeploymentfrequencychart) | **Get** /api/v2/engineering-insights/charts/deployments/frequency | Get deployment frequency chart data
*InsightsChartsBetaApi* | [**GetFlagStatusChart**](docs/InsightsChartsBetaApi.md#getflagstatuschart) | **Get** /api/v2/engineering-insights/charts/flags/status | Get flag status chart data
*InsightsChartsBetaApi* | [**GetLeadTimeChart**](docs/InsightsChartsBetaApi.md#getleadtimechart) | **Get** /api/v2/engineering-insights/charts/lead-time | Get lead time chart data
*InsightsChartsBetaApi* | [**GetReleaseFrequencyChart**](docs/InsightsChartsBetaApi.md#getreleasefrequencychart) | **Get** /api/v2/engineering-insights/charts/releases/frequency | Get release frequency chart data
*InsightsChartsBetaApi* | [**GetStaleFlagsChart**](docs/InsightsChartsBetaApi.md#getstaleflagschart) | **Get** /api/v2/engineering-insights/charts/flags/stale | Get stale flags chart data
*InsightsDeploymentsBetaApi* | [**CreateDeploymentEvent**](docs/InsightsDeploymentsBetaApi.md#createdeploymentevent) | **Post** /api/v2/engineering-insights/deployment-events | Create deployment event
*InsightsDeploymentsBetaApi* | [**GetDeployment**](docs/InsightsDeploymentsBetaApi.md#getdeployment) | **Get** /api/v2/engineering-insights/deployments/{deploymentID} | Get deployment
*InsightsDeploymentsBetaApi* | [**GetDeployments**](docs/InsightsDeploymentsBetaApi.md#getdeployments) | **Get** /api/v2/engineering-insights/deployments | List deployments
*InsightsDeploymentsBetaApi* | [**UpdateDeployment**](docs/InsightsDeploymentsBetaApi.md#updatedeployment) | **Patch** /api/v2/engineering-insights/deployments/{deploymentID} | Update deployment
*InsightsFlagEventsBetaApi* | [**GetFlagEvents**](docs/InsightsFlagEventsBetaApi.md#getflagevents) | **Get** /api/v2/engineering-insights/flag-events | List flag events
*InsightsPullRequestsBetaApi* | [**GetPullRequests**](docs/InsightsPullRequestsBetaApi.md#getpullrequests) | **Get** /api/v2/engineering-insights/pull-requests | List pull requests
*InsightsRepositoriesBetaApi* | [**AssociateRepositoriesAndProjects**](docs/InsightsRepositoriesBetaApi.md#associaterepositoriesandprojects) | **Put** /api/v2/engineering-insights/repositories/projects | Associate repositories with projects
*InsightsRepositoriesBetaApi* | [**DeleteRepositoryProject**](docs/InsightsRepositoriesBetaApi.md#deleterepositoryproject) | **Delete** /api/v2/engineering-insights/repositories/{repositoryKey}/projects/{projectKey} | Remove repository project association
*InsightsRepositoriesBetaApi* | [**GetInsightsRepositories**](docs/InsightsRepositoriesBetaApi.md#getinsightsrepositories) | **Get** /api/v2/engineering-insights/repositories | List repositories
*InsightsScoresBetaApi* | [**CreateInsightGroup**](docs/InsightsScoresBetaApi.md#createinsightgroup) | **Post** /api/v2/engineering-insights/insights/group | Create insight group
*InsightsScoresBetaApi* | [**DeleteInsightGroup**](docs/InsightsScoresBetaApi.md#deleteinsightgroup) | **Delete** /api/v2/engineering-insights/insights/groups/{insightGroupKey} | Delete insight group
*InsightsScoresBetaApi* | [**GetInsightGroup**](docs/InsightsScoresBetaApi.md#getinsightgroup) | **Get** /api/v2/engineering-insights/insights/groups/{insightGroupKey} | Get insight group
*InsightsScoresBetaApi* | [**GetInsightGroups**](docs/InsightsScoresBetaApi.md#getinsightgroups) | **Get** /api/v2/engineering-insights/insights/groups | List insight groups
*InsightsScoresBetaApi* | [**GetInsightsScores**](docs/InsightsScoresBetaApi.md#getinsightsscores) | **Get** /api/v2/engineering-insights/insights/scores | Get insight scores
*InsightsScoresBetaApi* | [**PatchInsightGroup**](docs/InsightsScoresBetaApi.md#patchinsightgroup) | **Patch** /api/v2/engineering-insights/insights/groups/{insightGroupKey} | Patch insight group
*IntegrationAuditLogSubscriptionsApi* | [**CreateSubscription**](docs/IntegrationAuditLogSubscriptionsApi.md#createsubscription) | **Post** /api/v2/integrations/{integrationKey} | Create audit log subscription
*IntegrationAuditLogSubscriptionsApi* | [**DeleteSubscription**](docs/IntegrationAuditLogSubscriptionsApi.md#deletesubscription) | **Delete** /api/v2/integrations/{integrationKey}/{id} | Delete audit log subscription
*IntegrationAuditLogSubscriptionsApi* | [**GetSubscriptionByID**](docs/IntegrationAuditLogSubscriptionsApi.md#getsubscriptionbyid) | **Get** /api/v2/integrations/{integrationKey}/{id} | Get audit log subscription by ID
*IntegrationAuditLogSubscriptionsApi* | [**GetSubscriptions**](docs/IntegrationAuditLogSubscriptionsApi.md#getsubscriptions) | **Get** /api/v2/integrations/{integrationKey} | Get audit log subscriptions by integration
*IntegrationAuditLogSubscriptionsApi* | [**UpdateSubscription**](docs/IntegrationAuditLogSubscriptionsApi.md#updatesubscription) | **Patch** /api/v2/integrations/{integrationKey}/{id} | Update audit log subscription
*IntegrationDeliveryConfigurationsBetaApi* | [**CreateIntegrationDeliveryConfiguration**](docs/IntegrationDeliveryConfigurationsBetaApi.md#createintegrationdeliveryconfiguration) | **Post** /api/v2/integration-capabilities/featureStore/{projectKey}/{environmentKey}/{integrationKey} | Create delivery configuration
*IntegrationDeliveryConfigurationsBetaApi* | [**DeleteIntegrationDeliveryConfiguration**](docs/IntegrationDeliveryConfigurationsBetaApi.md#deleteintegrationdeliveryconfiguration) | **Delete** /api/v2/integration-capabilities/featureStore/{projectKey}/{environmentKey}/{integrationKey}/{id} | Delete delivery configuration
*IntegrationDeliveryConfigurationsBetaApi* | [**GetIntegrationDeliveryConfigurationByEnvironment**](docs/IntegrationDeliveryConfigurationsBetaApi.md#getintegrationdeliveryconfigurationbyenvironment) | **Get** /api/v2/integration-capabilities/featureStore/{projectKey}/{environmentKey} | Get delivery configurations by environment
*IntegrationDeliveryConfigurationsBetaApi* | [**GetIntegrationDeliveryConfigurationById**](docs/IntegrationDeliveryConfigurationsBetaApi.md#getintegrationdeliveryconfigurationbyid) | **Get** /api/v2/integration-capabilities/featureStore/{projectKey}/{environmentKey}/{integrationKey}/{id} | Get delivery configuration by ID
*IntegrationDeliveryConfigurationsBetaApi* | [**GetIntegrationDeliveryConfigurations**](docs/IntegrationDeliveryConfigurationsBetaApi.md#getintegrationdeliveryconfigurations) | **Get** /api/v2/integration-capabilities/featureStore | List all delivery configurations
*IntegrationDeliveryConfigurationsBetaApi* | [**PatchIntegrationDeliveryConfiguration**](docs/IntegrationDeliveryConfigurationsBetaApi.md#patchintegrationdeliveryconfiguration) | **Patch** /api/v2/integration-capabilities/featureStore/{projectKey}/{environmentKey}/{integrationKey}/{id} | Update delivery configuration
*IntegrationDeliveryConfigurationsBetaApi* | [**ValidateIntegrationDeliveryConfiguration**](docs/IntegrationDeliveryConfigurationsBetaApi.md#validateintegrationdeliveryconfiguration) | **Post** /api/v2/integration-capabilities/featureStore/{projectKey}/{environmentKey}/{integrationKey}/{id}/validate | Validate delivery configuration
*IntegrationsBetaApi* | [**CreateIntegrationConfiguration**](docs/IntegrationsBetaApi.md#createintegrationconfiguration) | **Post** /api/v2/integration-configurations/keys/{integrationKey} | Create integration configuration
*IntegrationsBetaApi* | [**DeleteIntegrationConfiguration**](docs/IntegrationsBetaApi.md#deleteintegrationconfiguration) | **Delete** /api/v2/integration-configurations/{integrationConfigurationId} | Delete integration configuration
*IntegrationsBetaApi* | [**GetAllIntegrationConfigurations**](docs/IntegrationsBetaApi.md#getallintegrationconfigurations) | **Get** /api/v2/integration-configurations/keys/{integrationKey} | Get all configurations for the integration
*IntegrationsBetaApi* | [**GetIntegrationConfiguration**](docs/IntegrationsBetaApi.md#getintegrationconfiguration) | **Get** /api/v2/integration-configurations/{integrationConfigurationId} | Get an integration configuration
*IntegrationsBetaApi* | [**UpdateIntegrationConfiguration**](docs/IntegrationsBetaApi.md#updateintegrationconfiguration) | **Patch** /api/v2/integration-configurations/{integrationConfigurationId} | Update integration configuration
*LayersApi* | [**CreateLayer**](docs/LayersApi.md#createlayer) | **Post** /api/v2/projects/{projectKey}/layers | Create layer
*LayersApi* | [**GetLayers**](docs/LayersApi.md#getlayers) | **Get** /api/v2/projects/{projectKey}/layers | Get layers
*LayersApi* | [**UpdateLayer**](docs/LayersApi.md#updatelayer) | **Patch** /api/v2/projects/{projectKey}/layers/{layerKey} | Update layer
*MetricsApi* | [**DeleteMetric**](docs/MetricsApi.md#deletemetric) | **Delete** /api/v2/metrics/{projectKey}/{metricKey} | Delete metric
*MetricsApi* | [**GetMetric**](docs/MetricsApi.md#getmetric) | **Get** /api/v2/metrics/{projectKey}/{metricKey} | Get metric
*MetricsApi* | [**GetMetrics**](docs/MetricsApi.md#getmetrics) | **Get** /api/v2/metrics/{projectKey} | List metrics
*MetricsApi* | [**PatchMetric**](docs/MetricsApi.md#patchmetric) | **Patch** /api/v2/metrics/{projectKey}/{metricKey} | Update metric
*MetricsApi* | [**PostMetric**](docs/MetricsApi.md#postmetric) | **Post** /api/v2/metrics/{projectKey} | Create metric
*MetricsBetaApi* | [**CreateMetricGroup**](docs/MetricsBetaApi.md#createmetricgroup) | **Post** /api/v2/projects/{projectKey}/metric-groups | Create metric group
*MetricsBetaApi* | [**DeleteMetricGroup**](docs/MetricsBetaApi.md#deletemetricgroup) | **Delete** /api/v2/projects/{projectKey}/metric-groups/{metricGroupKey} | Delete metric group
*MetricsBetaApi* | [**GetMetricGroup**](docs/MetricsBetaApi.md#getmetricgroup) | **Get** /api/v2/projects/{projectKey}/metric-groups/{metricGroupKey} | Get metric group
*MetricsBetaApi* | [**GetMetricGroups**](docs/MetricsBetaApi.md#getmetricgroups) | **Get** /api/v2/projects/{projectKey}/metric-groups | List metric groups
*MetricsBetaApi* | [**PatchMetricGroup**](docs/MetricsBetaApi.md#patchmetricgroup) | **Patch** /api/v2/projects/{projectKey}/metric-groups/{metricGroupKey} | Patch metric group
*OAuth2ClientsApi* | [**CreateOAuth2Client**](docs/OAuth2ClientsApi.md#createoauth2client) | **Post** /api/v2/oauth/clients | Create a LaunchDarkly OAuth 2.0 client
*OAuth2ClientsApi* | [**DeleteOAuthClient**](docs/OAuth2ClientsApi.md#deleteoauthclient) | **Delete** /api/v2/oauth/clients/{clientId} | Delete OAuth 2.0 client
*OAuth2ClientsApi* | [**GetOAuthClientById**](docs/OAuth2ClientsApi.md#getoauthclientbyid) | **Get** /api/v2/oauth/clients/{clientId} | Get client by ID
*OAuth2ClientsApi* | [**GetOAuthClients**](docs/OAuth2ClientsApi.md#getoauthclients) | **Get** /api/v2/oauth/clients | Get clients
*OAuth2ClientsApi* | [**PatchOAuthClient**](docs/OAuth2ClientsApi.md#patchoauthclient) | **Patch** /api/v2/oauth/clients/{clientId} | Patch client by ID
*OtherApi* | [**GetCallerIdentity**](docs/OtherApi.md#getcalleridentity) | **Get** /api/v2/caller-identity | Identify the caller
*OtherApi* | [**GetIps**](docs/OtherApi.md#getips) | **Get** /api/v2/public-ip-list | Gets the public IP list
*OtherApi* | [**GetOpenapiSpec**](docs/OtherApi.md#getopenapispec) | **Get** /api/v2/openapi.json | Gets the OpenAPI spec in json
*OtherApi* | [**GetRoot**](docs/OtherApi.md#getroot) | **Get** /api/v2 | Root resource
*OtherApi* | [**GetVersions**](docs/OtherApi.md#getversions) | **Get** /api/v2/versions | Get version information
*PersistentStoreIntegrationsBetaApi* | [**CreateBigSegmentStoreIntegration**](docs/PersistentStoreIntegrationsBetaApi.md#createbigsegmentstoreintegration) | **Post** /api/v2/integration-capabilities/big-segment-store/{projectKey}/{environmentKey}/{integrationKey} | Create big segment store integration
*PersistentStoreIntegrationsBetaApi* | [**DeleteBigSegmentStoreIntegration**](docs/PersistentStoreIntegrationsBetaApi.md#deletebigsegmentstoreintegration) | **Delete** /api/v2/integration-capabilities/big-segment-store/{projectKey}/{environmentKey}/{integrationKey}/{integrationId} | Delete big segment store integration
*PersistentStoreIntegrationsBetaApi* | [**GetBigSegmentStoreIntegration**](docs/PersistentStoreIntegrationsBetaApi.md#getbigsegmentstoreintegration) | **Get** /api/v2/integration-capabilities/big-segment-store/{projectKey}/{environmentKey}/{integrationKey}/{integrationId} | Get big segment store integration by ID
*PersistentStoreIntegrationsBetaApi* | [**GetBigSegmentStoreIntegrations**](docs/PersistentStoreIntegrationsBetaApi.md#getbigsegmentstoreintegrations) | **Get** /api/v2/integration-capabilities/big-segment-store | List all big segment store integrations
*PersistentStoreIntegrationsBetaApi* | [**PatchBigSegmentStoreIntegration**](docs/PersistentStoreIntegrationsBetaApi.md#patchbigsegmentstoreintegration) | **Patch** /api/v2/integration-capabilities/big-segment-store/{projectKey}/{environmentKey}/{integrationKey}/{integrationId} | Update big segment store integration
*ProjectsApi* | [**DeleteProject**](docs/ProjectsApi.md#deleteproject) | **Delete** /api/v2/projects/{projectKey} | Delete project
*ProjectsApi* | [**GetFlagDefaultsByProject**](docs/ProjectsApi.md#getflagdefaultsbyproject) | **Get** /api/v2/projects/{projectKey}/flag-defaults | Get flag defaults for project
*ProjectsApi* | [**GetProject**](docs/ProjectsApi.md#getproject) | **Get** /api/v2/projects/{projectKey} | Get project
*ProjectsApi* | [**GetProjects**](docs/ProjectsApi.md#getprojects) | **Get** /api/v2/projects | List projects
*ProjectsApi* | [**PatchFlagDefaultsByProject**](docs/ProjectsApi.md#patchflagdefaultsbyproject) | **Patch** /api/v2/projects/{projectKey}/flag-defaults | Update flag default for project
*ProjectsApi* | [**PatchProject**](docs/ProjectsApi.md#patchproject) | **Patch** /api/v2/projects/{projectKey} | Update project
*ProjectsApi* | [**PostProject**](docs/ProjectsApi.md#postproject) | **Post** /api/v2/projects | Create project
*ProjectsApi* | [**PutFlagDefaultsByProject**](docs/ProjectsApi.md#putflagdefaultsbyproject) | **Put** /api/v2/projects/{projectKey}/flag-defaults | Create or update flag defaults for project
*RelayProxyConfigurationsApi* | [**DeleteRelayAutoConfig**](docs/RelayProxyConfigurationsApi.md#deleterelayautoconfig) | **Delete** /api/v2/account/relay-auto-configs/{id} | Delete Relay Proxy config by ID
*RelayProxyConfigurationsApi* | [**GetRelayProxyConfig**](docs/RelayProxyConfigurationsApi.md#getrelayproxyconfig) | **Get** /api/v2/account/relay-auto-configs/{id} | Get Relay Proxy config
*RelayProxyConfigurationsApi* | [**GetRelayProxyConfigs**](docs/RelayProxyConfigurationsApi.md#getrelayproxyconfigs) | **Get** /api/v2/account/relay-auto-configs | List Relay Proxy configs
*RelayProxyConfigurationsApi* | [**PatchRelayAutoConfig**](docs/RelayProxyConfigurationsApi.md#patchrelayautoconfig) | **Patch** /api/v2/account/relay-auto-configs/{id} | Update a Relay Proxy config
*RelayProxyConfigurationsApi* | [**PostRelayAutoConfig**](docs/RelayProxyConfigurationsApi.md#postrelayautoconfig) | **Post** /api/v2/account/relay-auto-configs | Create a new Relay Proxy config
*RelayProxyConfigurationsApi* | [**ResetRelayAutoConfig**](docs/RelayProxyConfigurationsApi.md#resetrelayautoconfig) | **Post** /api/v2/account/relay-auto-configs/{id}/reset | Reset Relay Proxy configuration key
*ReleasePipelinesDeprecatedApi* | [**CreateReleaseForFlag**](docs/ReleasePipelinesDeprecatedApi.md#createreleaseforflag) | **Put** /api/v2/projects/{projectKey}/flags/{flagKey}/release | Create a new release for flag
*ReleasePipelinesDeprecatedApi* | [**DeleteReleaseByFlagKey**](docs/ReleasePipelinesDeprecatedApi.md#deletereleasebyflagkey) | **Delete** /api/v2/flags/{projectKey}/{flagKey}/release | Delete a release for flag
*ReleasePipelinesDeprecatedApi* | [**DeleteReleasePipeline**](docs/ReleasePipelinesDeprecatedApi.md#deletereleasepipeline) | **Delete** /api/v2/projects/{projectKey}/release-pipelines/{pipelineKey} | Delete release pipeline
*ReleasePipelinesDeprecatedApi* | [**GetAllReleasePipelines**](docs/ReleasePipelinesDeprecatedApi.md#getallreleasepipelines) | **Get** /api/v2/projects/{projectKey}/release-pipelines | Get all release pipelines
*ReleasePipelinesDeprecatedApi* | [**GetAllReleaseProgressionsForReleasePipeline**](docs/ReleasePipelinesDeprecatedApi.md#getallreleaseprogressionsforreleasepipeline) | **Get** /api/v2/projects/{projectKey}/release-pipelines/{pipelineKey}/releases | Get release progressions for release pipeline
*ReleasePipelinesDeprecatedApi* | [**GetReleaseByFlagKey**](docs/ReleasePipelinesDeprecatedApi.md#getreleasebyflagkey) | **Get** /api/v2/flags/{projectKey}/{flagKey}/release | Get release for flag
*ReleasePipelinesDeprecatedApi* | [**GetReleasePipelineByKey**](docs/ReleasePipelinesDeprecatedApi.md#getreleasepipelinebykey) | **Get** /api/v2/projects/{projectKey}/release-pipelines/{pipelineKey} | Get release pipeline by key
*ReleasePipelinesDeprecatedApi* | [**PatchReleaseByFlagKey**](docs/ReleasePipelinesDeprecatedApi.md#patchreleasebyflagkey) | **Patch** /api/v2/flags/{projectKey}/{flagKey}/release | Patch release for flag
*ReleasePipelinesDeprecatedApi* | [**PostReleasePipeline**](docs/ReleasePipelinesDeprecatedApi.md#postreleasepipeline) | **Post** /api/v2/projects/{projectKey}/release-pipelines | Create a release pipeline
*ReleasePipelinesDeprecatedApi* | [**PutReleasePipeline**](docs/ReleasePipelinesDeprecatedApi.md#putreleasepipeline) | **Put** /api/v2/projects/{projectKey}/release-pipelines/{pipelineKey} | Update a release pipeline
*ReleasePipelinesDeprecatedApi* | [**UpdatePhaseStatus**](docs/ReleasePipelinesDeprecatedApi.md#updatephasestatus) | **Put** /api/v2/projects/{projectKey}/flags/{flagKey}/release/phases/{phaseId} | Update phase status for release
*SDKKeysBetaApi* | [**DeleteSdkKeyByKey**](docs/SDKKeysBetaApi.md#deletesdkkeybykey) | **Delete** /api/v2/projects/{projectKey}/environments/{environmentKey}/sdk-keys/{sdkKeyKey} | Delete SDK key
*SDKKeysBetaApi* | [**GetProjectSdkKeys**](docs/SDKKeysBetaApi.md#getprojectsdkkeys) | **Get** /api/v2/projects/{projectKey}/sdk-keys | Get all project SDK keys
*SDKKeysBetaApi* | [**GetSdkKeyByKey**](docs/SDKKeysBetaApi.md#getsdkkeybykey) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/sdk-keys/{sdkKeyKey} | Get SDK key
*SDKKeysBetaApi* | [**GetSdkKeys**](docs/SDKKeysBetaApi.md#getsdkkeys) | **Get** /api/v2/projects/{projectKey}/environments/{environmentKey}/sdk-keys | Get all environment SDK keys
*SDKKeysBetaApi* | [**PatchSdkKeyByKey**](docs/SDKKeysBetaApi.md#patchsdkkeybykey) | **Patch** /api/v2/projects/{projectKey}/environments/{environmentKey}/sdk-keys/{sdkKeyKey} | Update SDK key
*SDKKeysBetaApi* | [**PostSdkKey**](docs/SDKKeysBetaApi.md#postsdkkey) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/sdk-keys | Create SDK key
*SDKKeysBetaApi* | [**PutSdkKeyViews**](docs/SDKKeysBetaApi.md#putsdkkeyviews) | **Put** /api/v2/projects/{projectKey}/environments/{environmentKey}/sdk-keys/{sdkKeyKey}/views | Replace SDK key views
*ScheduledChangesApi* | [**DeleteFlagConfigScheduledChanges**](docs/ScheduledChangesApi.md#deleteflagconfigscheduledchanges) | **Delete** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/scheduled-changes/{id} | Delete scheduled changes workflow
*ScheduledChangesApi* | [**GetFeatureFlagScheduledChange**](docs/ScheduledChangesApi.md#getfeatureflagscheduledchange) | **Get** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/scheduled-changes/{id} | Get a scheduled change
*ScheduledChangesApi* | [**GetFlagConfigScheduledChanges**](docs/ScheduledChangesApi.md#getflagconfigscheduledchanges) | **Get** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/scheduled-changes | List scheduled changes
*ScheduledChangesApi* | [**PatchFlagConfigScheduledChange**](docs/ScheduledChangesApi.md#patchflagconfigscheduledchange) | **Patch** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/scheduled-changes/{id} | Update scheduled changes workflow
*ScheduledChangesApi* | [**PostFlagConfigScheduledChanges**](docs/ScheduledChangesApi.md#postflagconfigscheduledchanges) | **Post** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/scheduled-changes | Create scheduled changes workflow
*SegmentsApi* | [**CreateBigSegmentExport**](docs/SegmentsApi.md#createbigsegmentexport) | **Post** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/exports | Create big segment export
*SegmentsApi* | [**CreateBigSegmentImport**](docs/SegmentsApi.md#createbigsegmentimport) | **Post** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/imports | Create big segment import
*SegmentsApi* | [**DeleteSegment**](docs/SegmentsApi.md#deletesegment) | **Delete** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey} | Delete segment
*SegmentsApi* | [**DeleteSegmentScheduledChange**](docs/SegmentsApi.md#deletesegmentscheduledchange) | **Delete** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/scheduled-changes/{id} | Delete a scheduled change for a segment
*SegmentsApi* | [**GetBigSegmentExport**](docs/SegmentsApi.md#getbigsegmentexport) | **Get** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/exports/{exportID} | Get big segment export
*SegmentsApi* | [**GetBigSegmentImport**](docs/SegmentsApi.md#getbigsegmentimport) | **Get** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/imports/{importID} | Get big segment import
*SegmentsApi* | [**GetContextInstanceSegmentsMembershipByEnv**](docs/SegmentsApi.md#getcontextinstancesegmentsmembershipbyenv) | **Post** /api/v2/projects/{projectKey}/environments/{environmentKey}/segments/evaluate | List segment memberships for context instance
*SegmentsApi* | [**GetExpiringTargetsForSegment**](docs/SegmentsApi.md#getexpiringtargetsforsegment) | **Get** /api/v2/segments/{projectKey}/{segmentKey}/expiring-targets/{environmentKey} | Get expiring targets for segment
*SegmentsApi* | [**GetExpiringUserTargetsForSegment**](docs/SegmentsApi.md#getexpiringusertargetsforsegment) | **Get** /api/v2/segments/{projectKey}/{segmentKey}/expiring-user-targets/{environmentKey} | Get expiring user targets for segment
*SegmentsApi* | [**GetSegment**](docs/SegmentsApi.md#getsegment) | **Get** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey} | Get segment
*SegmentsApi* | [**GetSegmentMembershipForContext**](docs/SegmentsApi.md#getsegmentmembershipforcontext) | **Get** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/contexts/{contextKey} | Get big segment membership for context
*SegmentsApi* | [**GetSegmentMembershipForUser**](docs/SegmentsApi.md#getsegmentmembershipforuser) | **Get** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/users/{userKey} | Get big segment membership for user
*SegmentsApi* | [**GetSegmentScheduledChange**](docs/SegmentsApi.md#getsegmentscheduledchange) | **Get** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/scheduled-changes/{id} | Get a scheduled change for a segment
*SegmentsApi* | [**GetSegmentScheduledChanges**](docs/SegmentsApi.md#getsegmentscheduledchanges) | **Get** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/scheduled-changes | List scheduled changes for a segment
*SegmentsApi* | [**GetSegments**](docs/SegmentsApi.md#getsegments) | **Get** /api/v2/segments/{projectKey}/{environmentKey} | List segments
*SegmentsApi* | [**PatchExpiringTargetsForSegment**](docs/SegmentsApi.md#patchexpiringtargetsforsegment) | **Patch** /api/v2/segments/{projectKey}/{segmentKey}/expiring-targets/{environmentKey} | Update expiring targets for segment
*SegmentsApi* | [**PatchExpiringUserTargetsForSegment**](docs/SegmentsApi.md#patchexpiringusertargetsforsegment) | **Patch** /api/v2/segments/{projectKey}/{segmentKey}/expiring-user-targets/{environmentKey} | Update expiring user targets for segment
*SegmentsApi* | [**PatchSegment**](docs/SegmentsApi.md#patchsegment) | **Patch** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey} | Patch segment
*SegmentsApi* | [**PatchSegmentScheduledChange**](docs/SegmentsApi.md#patchsegmentscheduledchange) | **Patch** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/scheduled-changes/{id} | Update a scheduled change for a segment
*SegmentsApi* | [**PostSegment**](docs/SegmentsApi.md#postsegment) | **Post** /api/v2/segments/{projectKey}/{environmentKey} | Create segment
*SegmentsApi* | [**PostSegmentScheduledChange**](docs/SegmentsApi.md#postsegmentscheduledchange) | **Post** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/scheduled-changes | Create a scheduled change for a segment
*SegmentsApi* | [**UpdateBigSegmentContextTargets**](docs/SegmentsApi.md#updatebigsegmentcontexttargets) | **Post** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/contexts | Update context targets on a big segment
*SegmentsApi* | [**UpdateBigSegmentTargets**](docs/SegmentsApi.md#updatebigsegmenttargets) | **Post** /api/v2/segments/{projectKey}/{environmentKey}/{segmentKey}/users | Update user context targets on a big segment
*TagsApi* | [**GetTags**](docs/TagsApi.md#gettags) | **Get** /api/v2/tags | List tags
*TeamsApi* | [**DeleteTeam**](docs/TeamsApi.md#deleteteam) | **Delete** /api/v2/teams/{teamKey} | Delete team
*TeamsApi* | [**GetTeam**](docs/TeamsApi.md#getteam) | **Get** /api/v2/teams/{teamKey} | Get team
*TeamsApi* | [**GetTeamMaintainers**](docs/TeamsApi.md#getteammaintainers) | **Get** /api/v2/teams/{teamKey}/maintainers | Get team maintainers
*TeamsApi* | [**GetTeamRoles**](docs/TeamsApi.md#getteamroles) | **Get** /api/v2/teams/{teamKey}/roles | Get team custom roles
*TeamsApi* | [**GetTeams**](docs/TeamsApi.md#getteams) | **Get** /api/v2/teams | List teams
*TeamsApi* | [**PatchTeam**](docs/TeamsApi.md#patchteam) | **Patch** /api/v2/teams/{teamKey} | Update team
*TeamsApi* | [**PostTeam**](docs/TeamsApi.md#postteam) | **Post** /api/v2/teams | Create team
*TeamsApi* | [**PostTeamMembers**](docs/TeamsApi.md#postteammembers) | **Post** /api/v2/teams/{teamKey}/members | Add multiple members to team
*TeamsBetaApi* | [**PatchTeams**](docs/TeamsBetaApi.md#patchteams) | **Patch** /api/v2/teams | Update teams
*UserSettingsApi* | [**GetExpiringFlagsForUser**](docs/UserSettingsApi.md#getexpiringflagsforuser) | **Get** /api/v2/users/{projectKey}/{userKey}/expiring-user-targets/{environmentKey} | Get expiring dates on flags for user
*UserSettingsApi* | [**GetUserFlagSetting**](docs/UserSettingsApi.md#getuserflagsetting) | **Get** /api/v2/users/{projectKey}/{environmentKey}/{userKey}/flags/{featureFlagKey} | Get flag setting for user
*UserSettingsApi* | [**GetUserFlagSettings**](docs/UserSettingsApi.md#getuserflagsettings) | **Get** /api/v2/users/{projectKey}/{environmentKey}/{userKey}/flags | List flag settings for user
*UserSettingsApi* | [**PatchExpiringFlagsForUser**](docs/UserSettingsApi.md#patchexpiringflagsforuser) | **Patch** /api/v2/users/{projectKey}/{userKey}/expiring-user-targets/{environmentKey} | Update expiring user target for flags
*UserSettingsApi* | [**PutFlagSetting**](docs/UserSettingsApi.md#putflagsetting) | **Put** /api/v2/users/{projectKey}/{environmentKey}/{userKey}/flags/{featureFlagKey} | Update flag settings for user
*UsersApi* | [**GetSearchUsers**](docs/UsersApi.md#getsearchusers) | **Get** /api/v2/user-search/{projectKey}/{environmentKey} | Find users
*UsersApi* | [**GetUser**](docs/UsersApi.md#getuser) | **Get** /api/v2/users/{projectKey}/{environmentKey}/{userKey} | Get user
*UsersApi* | [**GetUsers**](docs/UsersApi.md#getusers) | **Get** /api/v2/users/{projectKey}/{environmentKey} | List users
*ViewsApi* | [**CreateView**](docs/ViewsApi.md#createview) | **Post** /api/v2/projects/{projectKey}/views | Create view
*ViewsApi* | [**DeleteView**](docs/ViewsApi.md#deleteview) | **Delete** /api/v2/projects/{projectKey}/views/{viewKey} | Delete view
*ViewsApi* | [**GetLinkedResources**](docs/ViewsApi.md#getlinkedresources) | **Get** /api/v2/projects/{projectKey}/views/{viewKey}/linked/{resourceType} | Get linked resources
*ViewsApi* | [**GetLinkedViews**](docs/ViewsApi.md#getlinkedviews) | **Get** /api/v2/projects/{projectKey}/view-associations/{resourceType}/{resourceKey} | Get linked views for a given resource
*ViewsApi* | [**GetView**](docs/ViewsApi.md#getview) | **Get** /api/v2/projects/{projectKey}/views/{viewKey} | Get view
*ViewsApi* | [**GetViews**](docs/ViewsApi.md#getviews) | **Get** /api/v2/projects/{projectKey}/views | List views
*ViewsApi* | [**LinkResource**](docs/ViewsApi.md#linkresource) | **Post** /api/v2/projects/{projectKey}/views/{viewKey}/link/{resourceType} | Link resource
*ViewsApi* | [**UnlinkResource**](docs/ViewsApi.md#unlinkresource) | **Delete** /api/v2/projects/{projectKey}/views/{viewKey}/link/{resourceType} | Unlink resource
*ViewsApi* | [**UpdateView**](docs/ViewsApi.md#updateview) | **Patch** /api/v2/projects/{projectKey}/views/{viewKey} | Update view
*WebhooksApi* | [**DeleteWebhook**](docs/WebhooksApi.md#deletewebhook) | **Delete** /api/v2/webhooks/{id} | Delete webhook
*WebhooksApi* | [**GetAllWebhooks**](docs/WebhooksApi.md#getallwebhooks) | **Get** /api/v2/webhooks | List webhooks
*WebhooksApi* | [**GetWebhook**](docs/WebhooksApi.md#getwebhook) | **Get** /api/v2/webhooks/{id} | Get webhook
*WebhooksApi* | [**PatchWebhook**](docs/WebhooksApi.md#patchwebhook) | **Patch** /api/v2/webhooks/{id} | Update webhook
*WebhooksApi* | [**PostWebhook**](docs/WebhooksApi.md#postwebhook) | **Post** /api/v2/webhooks | Creates a webhook
*WorkflowTemplatesApi* | [**CreateWorkflowTemplate**](docs/WorkflowTemplatesApi.md#createworkflowtemplate) | **Post** /api/v2/templates | Create workflow template
*WorkflowTemplatesApi* | [**DeleteWorkflowTemplate**](docs/WorkflowTemplatesApi.md#deleteworkflowtemplate) | **Delete** /api/v2/templates/{templateKey} | Delete workflow template
*WorkflowTemplatesApi* | [**GetWorkflowTemplates**](docs/WorkflowTemplatesApi.md#getworkflowtemplates) | **Get** /api/v2/templates | Get workflow templates
*WorkflowsApi* | [**DeleteWorkflow**](docs/WorkflowsApi.md#deleteworkflow) | **Delete** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/workflows/{workflowId} | Delete workflow
*WorkflowsApi* | [**GetCustomWorkflow**](docs/WorkflowsApi.md#getcustomworkflow) | **Get** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/workflows/{workflowId} | Get custom workflow
*WorkflowsApi* | [**GetWorkflows**](docs/WorkflowsApi.md#getworkflows) | **Get** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/workflows | Get workflows
*WorkflowsApi* | [**PostWorkflow**](docs/WorkflowsApi.md#postworkflow) | **Post** /api/v2/projects/{projectKey}/flags/{featureFlagKey}/environments/{environmentKey}/workflows | Create workflow


## Documentation For Models

 - [AIConfig](docs/AIConfig.md)
 - [AIConfigDependency](docs/AIConfigDependency.md)
 - [AIConfigMaintainer](docs/AIConfigMaintainer.md)
 - [AIConfigPatch](docs/AIConfigPatch.md)
 - [AIConfigPost](docs/AIConfigPost.md)
 - [AIConfigRep](docs/AIConfigRep.md)
 - [AIConfigTargeting](docs/AIConfigTargeting.md)
 - [AIConfigTargetingDefaults](docs/AIConfigTargetingDefaults.md)
 - [AIConfigTargetingEnvironment](docs/AIConfigTargetingEnvironment.md)
 - [AIConfigTargetingEnvironmentFallthrough](docs/AIConfigTargetingEnvironmentFallthrough.md)
 - [AIConfigTargetingEnvironmentFallthroughRollout](docs/AIConfigTargetingEnvironmentFallthroughRollout.md)
 - [AIConfigTargetingEnvironmentFallthroughRolloutExperimentationAllocation](docs/AIConfigTargetingEnvironmentFallthroughRolloutExperimentationAllocation.md)
 - [AIConfigTargetingEnvironmentFallthroughRolloutVariation](docs/AIConfigTargetingEnvironmentFallthroughRolloutVariation.md)
 - [AIConfigTargetingEnvironmentRule](docs/AIConfigTargetingEnvironmentRule.md)
 - [AIConfigTargetingEnvironmentRuleClause](docs/AIConfigTargetingEnvironmentRuleClause.md)
 - [AIConfigTargetingEnvironmentTarget](docs/AIConfigTargetingEnvironmentTarget.md)
 - [AIConfigTargetingPatch](docs/AIConfigTargetingPatch.md)
 - [AIConfigTargetingVariation](docs/AIConfigTargetingVariation.md)
 - [AIConfigTargetingVariationValue](docs/AIConfigTargetingVariationValue.md)
 - [AIConfigVariation](docs/AIConfigVariation.md)
 - [AIConfigVariationPatch](docs/AIConfigVariationPatch.md)
 - [AIConfigVariationPost](docs/AIConfigVariationPost.md)
 - [AIConfigVariationsResponse](docs/AIConfigVariationsResponse.md)
 - [AIConfigs](docs/AIConfigs.md)
 - [AIConfigsSummary](docs/AIConfigsSummary.md)
 - [AITool](docs/AITool.md)
 - [AIToolPatch](docs/AIToolPatch.md)
 - [AIToolPost](docs/AIToolPost.md)
 - [AITools](docs/AITools.md)
 - [Access](docs/Access.md)
 - [AccessAllowedReason](docs/AccessAllowedReason.md)
 - [AccessAllowedRep](docs/AccessAllowedRep.md)
 - [AccessDenied](docs/AccessDenied.md)
 - [AccessDeniedReason](docs/AccessDeniedReason.md)
 - [AccessTokenPost](docs/AccessTokenPost.md)
 - [ActionInput](docs/ActionInput.md)
 - [ActionOutput](docs/ActionOutput.md)
 - [AdaptiveTrigger](docs/AdaptiveTrigger.md)
 - [AdaptiveTriggerInstruction](docs/AdaptiveTriggerInstruction.md)
 - [AdaptiveTriggerResourceKind](docs/AdaptiveTriggerResourceKind.md)
 - [AdaptiveTriggerTask](docs/AdaptiveTriggerTask.md)
 - [AdaptiveTriggers](docs/AdaptiveTriggers.md)
 - [AdaptiveTriggersPaginatedLinks](docs/AdaptiveTriggersPaginatedLinks.md)
 - [AgentGraph](docs/AgentGraph.md)
 - [AgentGraphEdge](docs/AgentGraphEdge.md)
 - [AgentGraphEdgePost](docs/AgentGraphEdgePost.md)
 - [AgentGraphMaintainer](docs/AgentGraphMaintainer.md)
 - [AgentGraphPatch](docs/AgentGraphPatch.md)
 - [AgentGraphPost](docs/AgentGraphPost.md)
 - [AgentGraphs](docs/AgentGraphs.md)
 - [AgentOptimization](docs/AgentOptimization.md)
 - [AgentOptimizationAcceptanceStatement](docs/AgentOptimizationAcceptanceStatement.md)
 - [AgentOptimizationJudge](docs/AgentOptimizationJudge.md)
 - [AgentOptimizationPatch](docs/AgentOptimizationPatch.md)
 - [AgentOptimizationPost](docs/AgentOptimizationPost.md)
 - [AgentOptimizationResult](docs/AgentOptimizationResult.md)
 - [AgentOptimizationResultActivity](docs/AgentOptimizationResultActivity.md)
 - [AgentOptimizationResultPatch](docs/AgentOptimizationResultPatch.md)
 - [AgentOptimizationResultPost](docs/AgentOptimizationResultPost.md)
 - [AgentOptimizationResultStatus](docs/AgentOptimizationResultStatus.md)
 - [AgentOptimizationResults](docs/AgentOptimizationResults.md)
 - [AgentOptimizationRun](docs/AgentOptimizationRun.md)
 - [AgentOptimizationRuns](docs/AgentOptimizationRuns.md)
 - [AgentOptimizations](docs/AgentOptimizations.md)
 - [AgentSkill](docs/AgentSkill.md)
 - [AgentSkillPatch](docs/AgentSkillPatch.md)
 - [AgentSkillPost](docs/AgentSkillPost.md)
 - [AgentSkillReference](docs/AgentSkillReference.md)
 - [AgentSkillReferences](docs/AgentSkillReferences.md)
 - [AgentSkills](docs/AgentSkills.md)
 - [AiConfigsAccess](docs/AiConfigsAccess.md)
 - [AiConfigsAccessAllowedReason](docs/AiConfigsAccessAllowedReason.md)
 - [AiConfigsAccessAllowedRep](docs/AiConfigsAccessAllowedRep.md)
 - [AiConfigsAccessDenied](docs/AiConfigsAccessDenied.md)
 - [AiConfigsAccessDeniedReason](docs/AiConfigsAccessDeniedReason.md)
 - [AiConfigsExperimentEnabledPeriodRep](docs/AiConfigsExperimentEnabledPeriodRep.md)
 - [AiConfigsExperimentEnvironmentSettingRep](docs/AiConfigsExperimentEnvironmentSettingRep.md)
 - [AiConfigsExperimentInfoRep](docs/AiConfigsExperimentInfoRep.md)
 - [AiConfigsFilter](docs/AiConfigsFilter.md)
 - [AiConfigsLegacyExperimentRep](docs/AiConfigsLegacyExperimentRep.md)
 - [AiConfigsLink](docs/AiConfigsLink.md)
 - [AiConfigsMaintainerTeam](docs/AiConfigsMaintainerTeam.md)
 - [AiConfigsMemberSummary](docs/AiConfigsMemberSummary.md)
 - [AiConfigsMetricDataSourceRefRep](docs/AiConfigsMetricDataSourceRefRep.md)
 - [AiConfigsMetricDenominatorRep](docs/AiConfigsMetricDenominatorRep.md)
 - [AiConfigsMetricEventDefaultRep](docs/AiConfigsMetricEventDefaultRep.md)
 - [AiConfigsMetricListingRep](docs/AiConfigsMetricListingRep.md)
 - [AiConfigsModification](docs/AiConfigsModification.md)
 - [AnalysisConfigInput](docs/AnalysisConfigInput.md)
 - [AnalysisConfigRep](docs/AnalysisConfigRep.md)
 - [AnnouncementAccess](docs/AnnouncementAccess.md)
 - [AnnouncementAccessAllowedReason](docs/AnnouncementAccessAllowedReason.md)
 - [AnnouncementAccessAllowedRep](docs/AnnouncementAccessAllowedRep.md)
 - [AnnouncementAccessDenied](docs/AnnouncementAccessDenied.md)
 - [AnnouncementAccessDeniedReason](docs/AnnouncementAccessDeniedReason.md)
 - [AnnouncementAccessRep](docs/AnnouncementAccessRep.md)
 - [AnnouncementLink](docs/AnnouncementLink.md)
 - [AnnouncementPaginatedLinks](docs/AnnouncementPaginatedLinks.md)
 - [AnnouncementPatchOperation](docs/AnnouncementPatchOperation.md)
 - [AnnouncementResponse](docs/AnnouncementResponse.md)
 - [AnnouncementResponseLinks](docs/AnnouncementResponseLinks.md)
 - [ApplicationCollectionRep](docs/ApplicationCollectionRep.md)
 - [ApplicationFlagCollectionRep](docs/ApplicationFlagCollectionRep.md)
 - [ApplicationMaintainerRep](docs/ApplicationMaintainerRep.md)
 - [ApplicationRep](docs/ApplicationRep.md)
 - [ApplicationVersionRep](docs/ApplicationVersionRep.md)
 - [ApplicationVersionsCollectionRep](docs/ApplicationVersionsCollectionRep.md)
 - [ApplicationViewCollectionRep](docs/ApplicationViewCollectionRep.md)
 - [ApplicationViewSummaryRep](docs/ApplicationViewSummaryRep.md)
 - [ApprovalRequestPatchInput](docs/ApprovalRequestPatchInput.md)
 - [ApprovalRequestResponse](docs/ApprovalRequestResponse.md)
 - [ApprovalRequestSetting](docs/ApprovalRequestSetting.md)
 - [ApprovalRequestSettingWithEnvs](docs/ApprovalRequestSettingWithEnvs.md)
 - [ApprovalRequestSettingsPatch](docs/ApprovalRequestSettingsPatch.md)
 - [ApprovalSettings](docs/ApprovalSettings.md)
 - [ApprovalsCapabilityConfig](docs/ApprovalsCapabilityConfig.md)
 - [AssignedToRep](docs/AssignedToRep.md)
 - [AssignmentDataSourceInput](docs/AssignmentDataSourceInput.md)
 - [Audience](docs/Audience.md)
 - [AudienceConfiguration](docs/AudienceConfiguration.md)
 - [AudiencePost](docs/AudiencePost.md)
 - [AuditLogEntryListingRep](docs/AuditLogEntryListingRep.md)
 - [AuditLogEntryListingRepCollection](docs/AuditLogEntryListingRepCollection.md)
 - [AuditLogEntryRep](docs/AuditLogEntryRep.md)
 - [AuditLogEventsHookCapabilityConfigPost](docs/AuditLogEventsHookCapabilityConfigPost.md)
 - [AuditLogEventsHookCapabilityConfigRep](docs/AuditLogEventsHookCapabilityConfigRep.md)
 - [AuthorizedAppDataRep](docs/AuthorizedAppDataRep.md)
 - [BigSegmentStoreIntegration](docs/BigSegmentStoreIntegration.md)
 - [BigSegmentStoreIntegrationCollection](docs/BigSegmentStoreIntegrationCollection.md)
 - [BigSegmentStoreIntegrationCollectionLinks](docs/BigSegmentStoreIntegrationCollectionLinks.md)
 - [BigSegmentStoreIntegrationLinks](docs/BigSegmentStoreIntegrationLinks.md)
 - [BigSegmentStoreStatus](docs/BigSegmentStoreStatus.md)
 - [BigSegmentTarget](docs/BigSegmentTarget.md)
 - [BooleanDefaults](docs/BooleanDefaults.md)
 - [BooleanFlagDefaults](docs/BooleanFlagDefaults.md)
 - [BranchCollectionRep](docs/BranchCollectionRep.md)
 - [BranchRep](docs/BranchRep.md)
 - [BulkEditMembersRep](docs/BulkEditMembersRep.md)
 - [BulkEditTeamsRep](docs/BulkEditTeamsRep.md)
 - [CallerIdentityRep](docs/CallerIdentityRep.md)
 - [CapabilityConfigPost](docs/CapabilityConfigPost.md)
 - [CapabilityConfigRep](docs/CapabilityConfigRep.md)
 - [Classifier](docs/Classifier.md)
 - [Clause](docs/Clause.md)
 - [CleanupBehavior](docs/CleanupBehavior.md)
 - [Client](docs/Client.md)
 - [ClientCollection](docs/ClientCollection.md)
 - [ClientSideAvailability](docs/ClientSideAvailability.md)
 - [ClientSideAvailabilityPost](docs/ClientSideAvailabilityPost.md)
 - [CompleteSetupPostBody](docs/CompleteSetupPostBody.md)
 - [CompletedBy](docs/CompletedBy.md)
 - [ConditionInput](docs/ConditionInput.md)
 - [ConditionOutput](docs/ConditionOutput.md)
 - [Conflict](docs/Conflict.md)
 - [ConflictOutput](docs/ConflictOutput.md)
 - [ContextAttributeName](docs/ContextAttributeName.md)
 - [ContextAttributeNames](docs/ContextAttributeNames.md)
 - [ContextAttributeNamesCollection](docs/ContextAttributeNamesCollection.md)
 - [ContextAttributeValue](docs/ContextAttributeValue.md)
 - [ContextAttributeValues](docs/ContextAttributeValues.md)
 - [ContextAttributeValuesCollection](docs/ContextAttributeValuesCollection.md)
 - [ContextInstanceEvaluation](docs/ContextInstanceEvaluation.md)
 - [ContextInstanceEvaluationReason](docs/ContextInstanceEvaluationReason.md)
 - [ContextInstanceEvaluations](docs/ContextInstanceEvaluations.md)
 - [ContextInstanceSegmentMembership](docs/ContextInstanceSegmentMembership.md)
 - [ContextInstanceSegmentMemberships](docs/ContextInstanceSegmentMemberships.md)
 - [ContextKindEnvironmentObservation](docs/ContextKindEnvironmentObservation.md)
 - [ContextKindRep](docs/ContextKindRep.md)
 - [ContextKindsCollectionRep](docs/ContextKindsCollectionRep.md)
 - [ContextRecord](docs/ContextRecord.md)
 - [ContextSearch](docs/ContextSearch.md)
 - [Contexts](docs/Contexts.md)
 - [CopiedFromEnv](docs/CopiedFromEnv.md)
 - [CoreLink](docs/CoreLink.md)
 - [CountBucket](docs/CountBucket.md)
 - [CountBucketsResult](docs/CountBucketsResult.md)
 - [CovariateInfoRep](docs/CovariateInfoRep.md)
 - [CreateAdaptiveTriggerRequest](docs/CreateAdaptiveTriggerRequest.md)
 - [CreateAnnouncementBody](docs/CreateAnnouncementBody.md)
 - [CreateApprovalRequestRequest](docs/CreateApprovalRequestRequest.md)
 - [CreateCopyFlagConfigApprovalRequestRequest](docs/CreateCopyFlagConfigApprovalRequestRequest.md)
 - [CreateFlagConfigApprovalRequestRequest](docs/CreateFlagConfigApprovalRequestRequest.md)
 - [CreateFlagReleasePlanRequest](docs/CreateFlagReleasePlanRequest.md)
 - [CreateIpAllowlistEntryRequest](docs/CreateIpAllowlistEntryRequest.md)
 - [CreatePhaseInput](docs/CreatePhaseInput.md)
 - [CreatePipelineReleaseInput](docs/CreatePipelineReleaseInput.md)
 - [CreateReleasePipelineInput](docs/CreateReleasePipelineInput.md)
 - [CreateWorkflowTemplateInput](docs/CreateWorkflowTemplateInput.md)
 - [CustomProperty](docs/CustomProperty.md)
 - [CustomRole](docs/CustomRole.md)
 - [CustomRolePost](docs/CustomRolePost.md)
 - [CustomRoles](docs/CustomRoles.md)
 - [CustomWorkflowInput](docs/CustomWorkflowInput.md)
 - [CustomWorkflowMeta](docs/CustomWorkflowMeta.md)
 - [CustomWorkflowOutput](docs/CustomWorkflowOutput.md)
 - [CustomWorkflowStageMeta](docs/CustomWorkflowStageMeta.md)
 - [CustomWorkflowsListingOutput](docs/CustomWorkflowsListingOutput.md)
 - [DataExportProjectIdentityIncompleteError](docs/DataExportProjectIdentityIncompleteError.md)
 - [DataExportProjectIdentityIncompleteErrorRep](docs/DataExportProjectIdentityIncompleteErrorRep.md)
 - [DataExportProjectRankComponentsRep](docs/DataExportProjectRankComponentsRep.md)
 - [DataExportProjectRankRep](docs/DataExportProjectRankRep.md)
 - [DataExportProjectRankingPageRep](docs/DataExportProjectRankingPageRep.md)
 - [DataExportProjectRankingRep](docs/DataExportProjectRankingRep.md)
 - [DataExportProjectRankingScopeRep](docs/DataExportProjectRankingScopeRep.md)
 - [DataExportSeriesListRep](docs/DataExportSeriesListRep.md)
 - [DefaultClientSideAvailability](docs/DefaultClientSideAvailability.md)
 - [DefaultClientSideAvailabilityPost](docs/DefaultClientSideAvailabilityPost.md)
 - [Defaults](docs/Defaults.md)
 - [DenominatorPost](docs/DenominatorPost.md)
 - [DependentExperimentRep](docs/DependentExperimentRep.md)
 - [DependentFlag](docs/DependentFlag.md)
 - [DependentFlagEnvironment](docs/DependentFlagEnvironment.md)
 - [DependentFlagsByEnvironment](docs/DependentFlagsByEnvironment.md)
 - [DependentMetricGroupRep](docs/DependentMetricGroupRep.md)
 - [DependentMetricGroupRepWithMetrics](docs/DependentMetricGroupRepWithMetrics.md)
 - [DependentMetricOrMetricGroupRep](docs/DependentMetricOrMetricGroupRep.md)
 - [DependentReleasePhaseRep](docs/DependentReleasePhaseRep.md)
 - [DeploymentCollectionRep](docs/DeploymentCollectionRep.md)
 - [DeploymentRep](docs/DeploymentRep.md)
 - [Destination](docs/Destination.md)
 - [DestinationPost](docs/DestinationPost.md)
 - [Destinations](docs/Destinations.md)
 - [DynamicOptionFiltersItems](docs/DynamicOptionFiltersItems.md)
 - [DynamicOptions](docs/DynamicOptions.md)
 - [DynamicOptionsParser](docs/DynamicOptionsParser.md)
 - [DynamicOptionsSource](docs/DynamicOptionsSource.md)
 - [Endpoint](docs/Endpoint.md)
 - [Environment](docs/Environment.md)
 - [EnvironmentPost](docs/EnvironmentPost.md)
 - [EnvironmentRelease](docs/EnvironmentRelease.md)
 - [EnvironmentReleaseAdvancementMode](docs/EnvironmentReleaseAdvancementMode.md)
 - [EnvironmentReleaseClause](docs/EnvironmentReleaseClause.md)
 - [EnvironmentReleaseCollection](docs/EnvironmentReleaseCollection.md)
 - [EnvironmentReleaseExistingRulePhaseInput](docs/EnvironmentReleaseExistingRulePhaseInput.md)
 - [EnvironmentReleaseLink](docs/EnvironmentReleaseLink.md)
 - [EnvironmentReleaseMetricInput](docs/EnvironmentReleaseMetricInput.md)
 - [EnvironmentReleaseNewRulePhaseInput](docs/EnvironmentReleaseNewRulePhaseInput.md)
 - [EnvironmentReleasePhase](docs/EnvironmentReleasePhase.md)
 - [EnvironmentReleasePhaseInput](docs/EnvironmentReleasePhaseInput.md)
 - [EnvironmentReleasePlan](docs/EnvironmentReleasePlan.md)
 - [EnvironmentReleasePlanClause](docs/EnvironmentReleasePlanClause.md)
 - [EnvironmentReleasePlanMetric](docs/EnvironmentReleasePlanMetric.md)
 - [EnvironmentReleasePlanPhase](docs/EnvironmentReleasePlanPhase.md)
 - [EnvironmentReleasePlanProgressiveRelease](docs/EnvironmentReleasePlanProgressiveRelease.md)
 - [EnvironmentReleasePlanProgressiveReleaseRep](docs/EnvironmentReleasePlanProgressiveReleaseRep.md)
 - [EnvironmentReleasePlanStep](docs/EnvironmentReleasePlanStep.md)
 - [EnvironmentReleasePlans](docs/EnvironmentReleasePlans.md)
 - [EnvironmentReleasePlansLink](docs/EnvironmentReleasePlansLink.md)
 - [EnvironmentReleasePlansPaginatedLinks](docs/EnvironmentReleasePlansPaginatedLinks.md)
 - [EnvironmentReleaseResolution](docs/EnvironmentReleaseResolution.md)
 - [EnvironmentReleaseStepInput](docs/EnvironmentReleaseStepInput.md)
 - [EnvironmentReleasesAccess](docs/EnvironmentReleasesAccess.md)
 - [EnvironmentReleasesAccessAllowedRep](docs/EnvironmentReleasesAccessAllowedRep.md)
 - [EnvironmentReleasesAccessDenied](docs/EnvironmentReleasesAccessDenied.md)
 - [EnvironmentReleasesFilter](docs/EnvironmentReleasesFilter.md)
 - [EnvironmentReleasesMemberSummary](docs/EnvironmentReleasesMemberSummary.md)
 - [EnvironmentReleasesMetricDenominatorRep](docs/EnvironmentReleasesMetricDenominatorRep.md)
 - [EnvironmentReleasesMetricListingRep](docs/EnvironmentReleasesMetricListingRep.md)
 - [EnvironmentReleasesModification](docs/EnvironmentReleasesModification.md)
 - [EnvironmentSummary](docs/EnvironmentSummary.md)
 - [Environments](docs/Environments.md)
 - [Error](docs/Error.md)
 - [EvaluationReason](docs/EvaluationReason.md)
 - [EvaluationRunExportError](docs/EvaluationRunExportError.md)
 - [EvaluationsSummary](docs/EvaluationsSummary.md)
 - [EventFilter](docs/EventFilter.md)
 - [ExecutionMode](docs/ExecutionMode.md)
 - [ExecutionOutput](docs/ExecutionOutput.md)
 - [ExpandableApprovalRequestResponse](docs/ExpandableApprovalRequestResponse.md)
 - [ExpandableApprovalRequestsResponse](docs/ExpandableApprovalRequestsResponse.md)
 - [ExpandedAIConfig](docs/ExpandedAIConfig.md)
 - [ExpandedDirectlyLinkedFlag](docs/ExpandedDirectlyLinkedFlag.md)
 - [ExpandedDirectlyLinkedFlags](docs/ExpandedDirectlyLinkedFlags.md)
 - [ExpandedDirectlyLinkedSegment](docs/ExpandedDirectlyLinkedSegment.md)
 - [ExpandedDirectlyLinkedSegments](docs/ExpandedDirectlyLinkedSegments.md)
 - [ExpandedExperimentRep](docs/ExpandedExperimentRep.md)
 - [ExpandedFlag](docs/ExpandedFlag.md)
 - [ExpandedFlagMaintainer](docs/ExpandedFlagMaintainer.md)
 - [ExpandedFlagRep](docs/ExpandedFlagRep.md)
 - [ExpandedLinkedAIConfigs](docs/ExpandedLinkedAIConfigs.md)
 - [ExpandedLinkedFlags](docs/ExpandedLinkedFlags.md)
 - [ExpandedLinkedMetrics](docs/ExpandedLinkedMetrics.md)
 - [ExpandedLinkedResources](docs/ExpandedLinkedResources.md)
 - [ExpandedLinkedResourcesFlags](docs/ExpandedLinkedResourcesFlags.md)
 - [ExpandedLinkedResourcesItems](docs/ExpandedLinkedResourcesItems.md)
 - [ExpandedLinkedResourcesSegments](docs/ExpandedLinkedResourcesSegments.md)
 - [ExpandedLinkedSegments](docs/ExpandedLinkedSegments.md)
 - [ExpandedMetric](docs/ExpandedMetric.md)
 - [ExpandedResourceRep](docs/ExpandedResourceRep.md)
 - [ExpandedSegment](docs/ExpandedSegment.md)
 - [Experiment](docs/Experiment.md)
 - [ExperimentAllocationRep](docs/ExperimentAllocationRep.md)
 - [ExperimentCollectionRep](docs/ExperimentCollectionRep.md)
 - [ExperimentEnabledPeriodRep](docs/ExperimentEnabledPeriodRep.md)
 - [ExperimentEnvironmentSettingRep](docs/ExperimentEnvironmentSettingRep.md)
 - [ExperimentInfoRep](docs/ExperimentInfoRep.md)
 - [ExperimentPatchInput](docs/ExperimentPatchInput.md)
 - [ExperimentPost](docs/ExperimentPost.md)
 - [ExperimentationLink](docs/ExperimentationLink.md)
 - [ExpiringTarget](docs/ExpiringTarget.md)
 - [ExpiringTargetError](docs/ExpiringTargetError.md)
 - [ExpiringTargetGetResponse](docs/ExpiringTargetGetResponse.md)
 - [ExpiringTargetPatchResponse](docs/ExpiringTargetPatchResponse.md)
 - [ExpiringUserTargetGetResponse](docs/ExpiringUserTargetGetResponse.md)
 - [ExpiringUserTargetItem](docs/ExpiringUserTargetItem.md)
 - [ExpiringUserTargetPatchResponse](docs/ExpiringUserTargetPatchResponse.md)
 - [Export](docs/Export.md)
 - [Extinction](docs/Extinction.md)
 - [ExtinctionCollectionRep](docs/ExtinctionCollectionRep.md)
 - [FailedResourceLink](docs/FailedResourceLink.md)
 - [FailureReasonRep](docs/FailureReasonRep.md)
 - [FeatureFlag](docs/FeatureFlag.md)
 - [FeatureFlagBody](docs/FeatureFlagBody.md)
 - [FeatureFlagConfig](docs/FeatureFlagConfig.md)
 - [FeatureFlagScheduledChange](docs/FeatureFlagScheduledChange.md)
 - [FeatureFlagScheduledChanges](docs/FeatureFlagScheduledChanges.md)
 - [FeatureFlagStatus](docs/FeatureFlagStatus.md)
 - [FeatureFlagStatusAcrossEnvironments](docs/FeatureFlagStatusAcrossEnvironments.md)
 - [FeatureFlagStatuses](docs/FeatureFlagStatuses.md)
 - [FeatureFlags](docs/FeatureFlags.md)
 - [FileRep](docs/FileRep.md)
 - [Filter](docs/Filter.md)
 - [FlagConfigApprovalRequestResponse](docs/FlagConfigApprovalRequestResponse.md)
 - [FlagConfigApprovalRequestsResponse](docs/FlagConfigApprovalRequestsResponse.md)
 - [FlagConfigEvaluation](docs/FlagConfigEvaluation.md)
 - [FlagConfigMigrationSettingsRep](docs/FlagConfigMigrationSettingsRep.md)
 - [FlagCopyConfigEnvironment](docs/FlagCopyConfigEnvironment.md)
 - [FlagCopyConfigPost](docs/FlagCopyConfigPost.md)
 - [FlagDefaultsRep](docs/FlagDefaultsRep.md)
 - [FlagEventCollectionRep](docs/FlagEventCollectionRep.md)
 - [FlagEventExperiment](docs/FlagEventExperiment.md)
 - [FlagEventExperimentCollection](docs/FlagEventExperimentCollection.md)
 - [FlagEventExperimentIteration](docs/FlagEventExperimentIteration.md)
 - [FlagEventImpactRep](docs/FlagEventImpactRep.md)
 - [FlagEventMemberRep](docs/FlagEventMemberRep.md)
 - [FlagEventRep](docs/FlagEventRep.md)
 - [FlagFollowersByProjEnvGetRep](docs/FlagFollowersByProjEnvGetRep.md)
 - [FlagFollowersGetRep](docs/FlagFollowersGetRep.md)
 - [FlagImportConfigurationPost](docs/FlagImportConfigurationPost.md)
 - [FlagImportIntegration](docs/FlagImportIntegration.md)
 - [FlagImportIntegrationCollection](docs/FlagImportIntegrationCollection.md)
 - [FlagImportIntegrationCollectionLinks](docs/FlagImportIntegrationCollectionLinks.md)
 - [FlagImportIntegrationLinks](docs/FlagImportIntegrationLinks.md)
 - [FlagImportStatus](docs/FlagImportStatus.md)
 - [FlagInput](docs/FlagInput.md)
 - [FlagLinkCollectionRep](docs/FlagLinkCollectionRep.md)
 - [FlagLinkMember](docs/FlagLinkMember.md)
 - [FlagLinkPost](docs/FlagLinkPost.md)
 - [FlagLinkRep](docs/FlagLinkRep.md)
 - [FlagListingRep](docs/FlagListingRep.md)
 - [FlagMigrationSettingsRep](docs/FlagMigrationSettingsRep.md)
 - [FlagPrerequisitePost](docs/FlagPrerequisitePost.md)
 - [FlagReferenceCollectionRep](docs/FlagReferenceCollectionRep.md)
 - [FlagReferenceRep](docs/FlagReferenceRep.md)
 - [FlagReleasePlan](docs/FlagReleasePlan.md)
 - [FlagReleasePlanEnvironment](docs/FlagReleasePlanEnvironment.md)
 - [FlagReleasePlanRequest](docs/FlagReleasePlanRequest.md)
 - [FlagReleasePlansError](docs/FlagReleasePlansError.md)
 - [FlagReleasePlansLink](docs/FlagReleasePlansLink.md)
 - [FlagReleasePlansPaginatedLinks](docs/FlagReleasePlansPaginatedLinks.md)
 - [FlagRep](docs/FlagRep.md)
 - [FlagScheduledChangesInput](docs/FlagScheduledChangesInput.md)
 - [FlagSempatch](docs/FlagSempatch.md)
 - [FlagStatusRep](docs/FlagStatusRep.md)
 - [FlagSummary](docs/FlagSummary.md)
 - [FlagTriggerInput](docs/FlagTriggerInput.md)
 - [FlagsSummary](docs/FlagsSummary.md)
 - [FollowFlagMember](docs/FollowFlagMember.md)
 - [FollowersPerFlag](docs/FollowersPerFlag.md)
 - [ForbiddenErrorRep](docs/ForbiddenErrorRep.md)
 - [FormVariable](docs/FormVariable.md)
 - [GenerateTrustPolicyPostRep](docs/GenerateTrustPolicyPostRep.md)
 - [GenerateWarehouseDestinationKeyPairPostRep](docs/GenerateWarehouseDestinationKeyPairPostRep.md)
 - [GetAnnouncementsPublic200Response](docs/GetAnnouncementsPublic200Response.md)
 - [HMACSignature](docs/HMACSignature.md)
 - [HeaderItems](docs/HeaderItems.md)
 - [HoldoutDetailRep](docs/HoldoutDetailRep.md)
 - [HoldoutPatchInput](docs/HoldoutPatchInput.md)
 - [HoldoutPostRequest](docs/HoldoutPostRequest.md)
 - [HoldoutRep](docs/HoldoutRep.md)
 - [HoldoutsCollectionRep](docs/HoldoutsCollectionRep.md)
 - [HunkRep](docs/HunkRep.md)
 - [IPAllowlistSelfLink](docs/IPAllowlistSelfLink.md)
 - [Import](docs/Import.md)
 - [InitiatorRep](docs/InitiatorRep.md)
 - [InsightGroup](docs/InsightGroup.md)
 - [InsightGroupCollection](docs/InsightGroupCollection.md)
 - [InsightGroupCollectionMetadata](docs/InsightGroupCollectionMetadata.md)
 - [InsightGroupCollectionScoreMetadata](docs/InsightGroupCollectionScoreMetadata.md)
 - [InsightGroupScores](docs/InsightGroupScores.md)
 - [InsightGroupsCountByIndicator](docs/InsightGroupsCountByIndicator.md)
 - [InsightPeriod](docs/InsightPeriod.md)
 - [InsightScores](docs/InsightScores.md)
 - [InsightsChart](docs/InsightsChart.md)
 - [InsightsChartBounds](docs/InsightsChartBounds.md)
 - [InsightsChartMetadata](docs/InsightsChartMetadata.md)
 - [InsightsChartMetric](docs/InsightsChartMetric.md)
 - [InsightsChartSeries](docs/InsightsChartSeries.md)
 - [InsightsChartSeriesDataPoint](docs/InsightsChartSeriesDataPoint.md)
 - [InsightsChartSeriesMetadata](docs/InsightsChartSeriesMetadata.md)
 - [InsightsChartSeriesMetadataAxis](docs/InsightsChartSeriesMetadataAxis.md)
 - [InsightsMetricIndicatorRange](docs/InsightsMetricIndicatorRange.md)
 - [InsightsMetricScore](docs/InsightsMetricScore.md)
 - [InsightsMetricTierDefinition](docs/InsightsMetricTierDefinition.md)
 - [InsightsRepository](docs/InsightsRepository.md)
 - [InsightsRepositoryCollection](docs/InsightsRepositoryCollection.md)
 - [InsightsRepositoryProject](docs/InsightsRepositoryProject.md)
 - [InsightsRepositoryProjectCollection](docs/InsightsRepositoryProjectCollection.md)
 - [InsightsRepositoryProjectMappings](docs/InsightsRepositoryProjectMappings.md)
 - [InstructionUserRequest](docs/InstructionUserRequest.md)
 - [Integration](docs/Integration.md)
 - [IntegrationConfigurationCollectionRep](docs/IntegrationConfigurationCollectionRep.md)
 - [IntegrationConfigurationPost](docs/IntegrationConfigurationPost.md)
 - [IntegrationConfigurationsRep](docs/IntegrationConfigurationsRep.md)
 - [IntegrationDeliveryConfiguration](docs/IntegrationDeliveryConfiguration.md)
 - [IntegrationDeliveryConfigurationCollection](docs/IntegrationDeliveryConfigurationCollection.md)
 - [IntegrationDeliveryConfigurationCollectionLinks](docs/IntegrationDeliveryConfigurationCollectionLinks.md)
 - [IntegrationDeliveryConfigurationLinks](docs/IntegrationDeliveryConfigurationLinks.md)
 - [IntegrationDeliveryConfigurationPost](docs/IntegrationDeliveryConfigurationPost.md)
 - [IntegrationDeliveryConfigurationResponse](docs/IntegrationDeliveryConfigurationResponse.md)
 - [IntegrationDeliveryConfigurationStatus](docs/IntegrationDeliveryConfigurationStatus.md)
 - [IntegrationMetadata](docs/IntegrationMetadata.md)
 - [IntegrationStatus](docs/IntegrationStatus.md)
 - [IntegrationStatusRep](docs/IntegrationStatusRep.md)
 - [IntegrationSubscriptionStatusRep](docs/IntegrationSubscriptionStatusRep.md)
 - [Integrations](docs/Integrations.md)
 - [InvalidRequestErrorRep](docs/InvalidRequestErrorRep.md)
 - [IpAllowlistEntryResponse](docs/IpAllowlistEntryResponse.md)
 - [IpAllowlistResponse](docs/IpAllowlistResponse.md)
 - [IpList](docs/IpList.md)
 - [IterationAssignmentDataSourceRep](docs/IterationAssignmentDataSourceRep.md)
 - [IterationInput](docs/IterationInput.md)
 - [IterationRep](docs/IterationRep.md)
 - [JudgeAttachment](docs/JudgeAttachment.md)
 - [JudgeConfiguration](docs/JudgeConfiguration.md)
 - [JudgeScore](docs/JudgeScore.md)
 - [LastSeenMetadata](docs/LastSeenMetadata.md)
 - [LayerCollectionRep](docs/LayerCollectionRep.md)
 - [LayerConfigurationRep](docs/LayerConfigurationRep.md)
 - [LayerPatchInput](docs/LayerPatchInput.md)
 - [LayerPost](docs/LayerPost.md)
 - [LayerRep](docs/LayerRep.md)
 - [LayerReservationRep](docs/LayerReservationRep.md)
 - [LayerSnapshotRep](docs/LayerSnapshotRep.md)
 - [LeadTimeStagesRep](docs/LeadTimeStagesRep.md)
 - [LegacyExperimentRep](docs/LegacyExperimentRep.md)
 - [Link](docs/Link.md)
 - [LinkResourceSuccessResponse](docs/LinkResourceSuccessResponse.md)
 - [ListFlagReleasePlansResponse](docs/ListFlagReleasePlansResponse.md)
 - [Maintainer](docs/Maintainer.md)
 - [MaintainerIdentifier](docs/MaintainerIdentifier.md)
 - [MaintainerIdentifierMember](docs/MaintainerIdentifierMember.md)
 - [MaintainerIdentifierTeam](docs/MaintainerIdentifierTeam.md)
 - [MaintainerMember](docs/MaintainerMember.md)
 - [MaintainerRep](docs/MaintainerRep.md)
 - [MaintainerResponse](docs/MaintainerResponse.md)
 - [MaintainerResponseMember](docs/MaintainerResponseMember.md)
 - [MaintainerResponseTeam](docs/MaintainerResponseTeam.md)
 - [MaintainerTeam](docs/MaintainerTeam.md)
 - [Member](docs/Member.md)
 - [MemberDataRep](docs/MemberDataRep.md)
 - [MemberImportItem](docs/MemberImportItem.md)
 - [MemberPermissionGrantSummaryRep](docs/MemberPermissionGrantSummaryRep.md)
 - [MemberSummary](docs/MemberSummary.md)
 - [MemberTeamSummaryRep](docs/MemberTeamSummaryRep.md)
 - [MemberTeamsPostInput](docs/MemberTeamsPostInput.md)
 - [Members](docs/Members.md)
 - [MembersPatchInput](docs/MembersPatchInput.md)
 - [Message](docs/Message.md)
 - [MethodNotAllowedErrorRep](docs/MethodNotAllowedErrorRep.md)
 - [MetricByVariation](docs/MetricByVariation.md)
 - [MetricCollectionRep](docs/MetricCollectionRep.md)
 - [MetricDataSourceRefRep](docs/MetricDataSourceRefRep.md)
 - [MetricDenominatorRep](docs/MetricDenominatorRep.md)
 - [MetricEventDefaultRep](docs/MetricEventDefaultRep.md)
 - [MetricGroupCollectionRep](docs/MetricGroupCollectionRep.md)
 - [MetricGroupPost](docs/MetricGroupPost.md)
 - [MetricGroupRep](docs/MetricGroupRep.md)
 - [MetricInGroupRep](docs/MetricInGroupRep.md)
 - [MetricInMetricGroupInput](docs/MetricInMetricGroupInput.md)
 - [MetricInput](docs/MetricInput.md)
 - [MetricListingRep](docs/MetricListingRep.md)
 - [MetricPost](docs/MetricPost.md)
 - [MetricRep](docs/MetricRep.md)
 - [MetricV2Rep](docs/MetricV2Rep.md)
 - [Metrics](docs/Metrics.md)
 - [MetricsSummary](docs/MetricsSummary.md)
 - [MigrationSafetyIssueRep](docs/MigrationSafetyIssueRep.md)
 - [MigrationSettingsPost](docs/MigrationSettingsPost.md)
 - [ModelConfig](docs/ModelConfig.md)
 - [ModelConfigPatch](docs/ModelConfigPatch.md)
 - [ModelConfigPost](docs/ModelConfigPost.md)
 - [ModelConfigs](docs/ModelConfigs.md)
 - [Modification](docs/Modification.md)
 - [MultiEnvironmentDependentFlag](docs/MultiEnvironmentDependentFlag.md)
 - [MultiEnvironmentDependentFlags](docs/MultiEnvironmentDependentFlags.md)
 - [MutableFieldsByStatusRep](docs/MutableFieldsByStatusRep.md)
 - [NamingConvention](docs/NamingConvention.md)
 - [NewMemberForm](docs/NewMemberForm.md)
 - [NotFoundErrorRep](docs/NotFoundErrorRep.md)
 - [OauthClientPost](docs/OauthClientPost.md)
 - [ObservabilityAlertSource](docs/ObservabilityAlertSource.md)
 - [OptionsArray](docs/OptionsArray.md)
 - [PaginatedLinks](docs/PaginatedLinks.md)
 - [ParameterDefault](docs/ParameterDefault.md)
 - [ParameterRep](docs/ParameterRep.md)
 - [ParentAndSelfLinks](docs/ParentAndSelfLinks.md)
 - [ParentLink](docs/ParentLink.md)
 - [ParentResourceRep](docs/ParentResourceRep.md)
 - [PatchFailedErrorRep](docs/PatchFailedErrorRep.md)
 - [PatchFlagsRequest](docs/PatchFlagsRequest.md)
 - [PatchIpAllowlistConfigRequest](docs/PatchIpAllowlistConfigRequest.md)
 - [PatchIpAllowlistEntryRequest](docs/PatchIpAllowlistEntryRequest.md)
 - [PatchOperation](docs/PatchOperation.md)
 - [PatchSegmentExpiringTargetInputRep](docs/PatchSegmentExpiringTargetInputRep.md)
 - [PatchSegmentExpiringTargetInstruction](docs/PatchSegmentExpiringTargetInstruction.md)
 - [PatchSegmentInstruction](docs/PatchSegmentInstruction.md)
 - [PatchSegmentRequest](docs/PatchSegmentRequest.md)
 - [PatchSegmentScheduledChangeInput](docs/PatchSegmentScheduledChangeInput.md)
 - [PatchUsersRequest](docs/PatchUsersRequest.md)
 - [PatchWithComment](docs/PatchWithComment.md)
 - [PermissionGrantInput](docs/PermissionGrantInput.md)
 - [Phase](docs/Phase.md)
 - [PhaseInfo](docs/PhaseInfo.md)
 - [PinnedSkillToolRef](docs/PinnedSkillToolRef.md)
 - [PipelineRelease](docs/PipelineRelease.md)
 - [PipelineReleaseAudience](docs/PipelineReleaseAudience.md)
 - [PipelineReleaseAudienceConfigInput](docs/PipelineReleaseAudienceConfigInput.md)
 - [PipelineReleaseGuardianConfiguration](docs/PipelineReleaseGuardianConfiguration.md)
 - [PipelineReleaseGuardianConfigurationInput](docs/PipelineReleaseGuardianConfigurationInput.md)
 - [PipelineReleasePhase](docs/PipelineReleasePhase.md)
 - [PipelineReleaseProgression](docs/PipelineReleaseProgression.md)
 - [PipelineReleaseProgressionCollection](docs/PipelineReleaseProgressionCollection.md)
 - [PostApprovalRequestApplyRequest](docs/PostApprovalRequestApplyRequest.md)
 - [PostApprovalRequestReviewRequest](docs/PostApprovalRequestReviewRequest.md)
 - [PostDeploymentEventInput](docs/PostDeploymentEventInput.md)
 - [PostEnvironmentReleasePlanRequest](docs/PostEnvironmentReleasePlanRequest.md)
 - [PostFlagScheduledChangesInput](docs/PostFlagScheduledChangesInput.md)
 - [PostInsightGroupParams](docs/PostInsightGroupParams.md)
 - [PostSegmentScheduledChangeInput](docs/PostSegmentScheduledChangeInput.md)
 - [Prerequisite](docs/Prerequisite.md)
 - [Project](docs/Project.md)
 - [ProjectPost](docs/ProjectPost.md)
 - [ProjectRep](docs/ProjectRep.md)
 - [ProjectSummary](docs/ProjectSummary.md)
 - [ProjectSummaryCollection](docs/ProjectSummaryCollection.md)
 - [Projects](docs/Projects.md)
 - [PromptSnippet](docs/PromptSnippet.md)
 - [PromptSnippetPatch](docs/PromptSnippetPatch.md)
 - [PromptSnippetPost](docs/PromptSnippetPost.md)
 - [PromptSnippets](docs/PromptSnippets.md)
 - [PullRequestCollectionRep](docs/PullRequestCollectionRep.md)
 - [PullRequestLeadTimeRep](docs/PullRequestLeadTimeRep.md)
 - [PullRequestRep](docs/PullRequestRep.md)
 - [PutBranch](docs/PutBranch.md)
 - [PutDefaultEnvironmentReleasePlanRequest](docs/PutDefaultEnvironmentReleasePlanRequest.md)
 - [PutEnvironmentReleasePlanRequest](docs/PutEnvironmentReleasePlanRequest.md)
 - [PutFlagReleasePlanRequest](docs/PutFlagReleasePlanRequest.md)
 - [QuickStats](docs/QuickStats.md)
 - [RandomizationSettingsPut](docs/RandomizationSettingsPut.md)
 - [RandomizationSettingsRep](docs/RandomizationSettingsRep.md)
 - [RandomizationUnitInput](docs/RandomizationUnitInput.md)
 - [RandomizationUnitRep](docs/RandomizationUnitRep.md)
 - [RateLimitedErrorRep](docs/RateLimitedErrorRep.md)
 - [RecentTriggerBody](docs/RecentTriggerBody.md)
 - [RedshiftDataExportCompletedArtifactsRep](docs/RedshiftDataExportCompletedArtifactsRep.md)
 - [ReferenceRep](docs/ReferenceRep.md)
 - [RelatedAIConfig](docs/RelatedAIConfig.md)
 - [RelatedExperiment](docs/RelatedExperiment.md)
 - [RelatedExperimentRep](docs/RelatedExperimentRep.md)
 - [RelatedFlag](docs/RelatedFlag.md)
 - [RelayAutoConfigCollectionRep](docs/RelayAutoConfigCollectionRep.md)
 - [RelayAutoConfigPost](docs/RelayAutoConfigPost.md)
 - [RelayAutoConfigRep](docs/RelayAutoConfigRep.md)
 - [ReleaseHealthCheckFailure](docs/ReleaseHealthCheckFailure.md)
 - [ReleaseHealthCheckKind](docs/ReleaseHealthCheckKind.md)
 - [ReleaseMetric](docs/ReleaseMetric.md)
 - [ReleaseMetricStatus](docs/ReleaseMetricStatus.md)
 - [ReleasePipeline](docs/ReleasePipeline.md)
 - [ReleasePipelineCollection](docs/ReleasePipelineCollection.md)
 - [ReleaseStatus](docs/ReleaseStatus.md)
 - [ReleaseStatusReason](docs/ReleaseStatusReason.md)
 - [ReleaseStep](docs/ReleaseStep.md)
 - [ReleaseType](docs/ReleaseType.md)
 - [RepositoryCollectionRep](docs/RepositoryCollectionRep.md)
 - [RepositoryPost](docs/RepositoryPost.md)
 - [RepositoryRep](docs/RepositoryRep.md)
 - [RequestTimeoutErrorRep](docs/RequestTimeoutErrorRep.md)
 - [ResourceAccess](docs/ResourceAccess.md)
 - [ResourceIDResponse](docs/ResourceIDResponse.md)
 - [ResourceId](docs/ResourceId.md)
 - [ResourceSummary](docs/ResourceSummary.md)
 - [RestrictedModelError](docs/RestrictedModelError.md)
 - [RestrictedModelsRequest](docs/RestrictedModelsRequest.md)
 - [RestrictedModelsResponse](docs/RestrictedModelsResponse.md)
 - [ReviewOutput](docs/ReviewOutput.md)
 - [ReviewResponse](docs/ReviewResponse.md)
 - [Rollout](docs/Rollout.md)
 - [RootResponse](docs/RootResponse.md)
 - [Rule](docs/Rule.md)
 - [RuleClause](docs/RuleClause.md)
 - [SdkKey](docs/SdkKey.md)
 - [SdkKeyForPutSdkKeyViews](docs/SdkKeyForPutSdkKeyViews.md)
 - [SdkKeyKind](docs/SdkKeyKind.md)
 - [SdkKeyListItem](docs/SdkKeyListItem.md)
 - [SdkKeyPatch](docs/SdkKeyPatch.md)
 - [SdkKeyPost](docs/SdkKeyPost.md)
 - [SdkKeyViewsPut](docs/SdkKeyViewsPut.md)
 - [SdkKeys](docs/SdkKeys.md)
 - [SdkKeysEnvironmentSummary](docs/SdkKeysEnvironmentSummary.md)
 - [SdkKeysForGetSdkKeys](docs/SdkKeysForGetSdkKeys.md)
 - [SdkKeysSelfLink](docs/SdkKeysSelfLink.md)
 - [SdkListRep](docs/SdkListRep.md)
 - [SdkVersionDetailsRep](docs/SdkVersionDetailsRep.md)
 - [SdkVersionListRep](docs/SdkVersionListRep.md)
 - [SdkVersionRep](docs/SdkVersionRep.md)
 - [SegmentBody](docs/SegmentBody.md)
 - [SegmentMetadata](docs/SegmentMetadata.md)
 - [SegmentScheduledChange](docs/SegmentScheduledChange.md)
 - [SegmentScheduledChangeStatus](docs/SegmentScheduledChangeStatus.md)
 - [SegmentScheduledChanges](docs/SegmentScheduledChanges.md)
 - [SegmentScheduledChangesLink](docs/SegmentScheduledChangesLink.md)
 - [SegmentTarget](docs/SegmentTarget.md)
 - [SegmentUserList](docs/SegmentUserList.md)
 - [SegmentUserState](docs/SegmentUserState.md)
 - [SegmentsSummary](docs/SegmentsSummary.md)
 - [SeriesListRep](docs/SeriesListRep.md)
 - [SeriesListRepFloat](docs/SeriesListRepFloat.md)
 - [SimpleHoldoutRep](docs/SimpleHoldoutRep.md)
 - [SkillToolRef](docs/SkillToolRef.md)
 - [SnippetReference](docs/SnippetReference.md)
 - [SnippetReferences](docs/SnippetReferences.md)
 - [SourceEnv](docs/SourceEnv.md)
 - [SourceFlag](docs/SourceFlag.md)
 - [StageInput](docs/StageInput.md)
 - [StageOutput](docs/StageOutput.md)
 - [StaleFlagData](docs/StaleFlagData.md)
 - [StartEnvironmentReleaseBadRequest](docs/StartEnvironmentReleaseBadRequest.md)
 - [StartEnvironmentReleaseRequest](docs/StartEnvironmentReleaseRequest.md)
 - [Statement](docs/Statement.md)
 - [StatementPost](docs/StatementPost.md)
 - [StatisticCollectionRep](docs/StatisticCollectionRep.md)
 - [StatisticRep](docs/StatisticRep.md)
 - [StatisticsRoot](docs/StatisticsRoot.md)
 - [StatusConflictErrorRep](docs/StatusConflictErrorRep.md)
 - [StatusResponse](docs/StatusResponse.md)
 - [StatusServiceUnavailable](docs/StatusServiceUnavailable.md)
 - [StopAutomatedReleaseAdaptiveTriggerInstruction](docs/StopAutomatedReleaseAdaptiveTriggerInstruction.md)
 - [StopEnvironmentReleaseRequest](docs/StopEnvironmentReleaseRequest.md)
 - [StoreIntegrationError](docs/StoreIntegrationError.md)
 - [SubjectDataRep](docs/SubjectDataRep.md)
 - [SubscriptionPost](docs/SubscriptionPost.md)
 - [TagsCollection](docs/TagsCollection.md)
 - [TagsLink](docs/TagsLink.md)
 - [Target](docs/Target.md)
 - [TargetResourceRep](docs/TargetResourceRep.md)
 - [Team](docs/Team.md)
 - [TeamCustomRole](docs/TeamCustomRole.md)
 - [TeamCustomRoles](docs/TeamCustomRoles.md)
 - [TeamImportsRep](docs/TeamImportsRep.md)
 - [TeamMaintainers](docs/TeamMaintainers.md)
 - [TeamMembers](docs/TeamMembers.md)
 - [TeamPatchInput](docs/TeamPatchInput.md)
 - [TeamPostInput](docs/TeamPostInput.md)
 - [TeamProjects](docs/TeamProjects.md)
 - [Teams](docs/Teams.md)
 - [TeamsPatchInput](docs/TeamsPatchInput.md)
 - [TimestampRep](docs/TimestampRep.md)
 - [Token](docs/Token.md)
 - [TokenSummary](docs/TokenSummary.md)
 - [Tokens](docs/Tokens.md)
 - [ToolReference](docs/ToolReference.md)
 - [ToolReferences](docs/ToolReferences.md)
 - [ToolSkillReference](docs/ToolSkillReference.md)
 - [TreatmentInput](docs/TreatmentInput.md)
 - [TreatmentParameterInput](docs/TreatmentParameterInput.md)
 - [TreatmentRep](docs/TreatmentRep.md)
 - [TriggerPost](docs/TriggerPost.md)
 - [TriggerType](docs/TriggerType.md)
 - [TriggerWorkflowCollectionRep](docs/TriggerWorkflowCollectionRep.md)
 - [TriggerWorkflowRep](docs/TriggerWorkflowRep.md)
 - [TrustPolicyDetails](docs/TrustPolicyDetails.md)
 - [TrustPolicyStatement](docs/TrustPolicyStatement.md)
 - [UnauthorizedErrorRep](docs/UnauthorizedErrorRep.md)
 - [UnlinkResourceSuccessResponse](docs/UnlinkResourceSuccessResponse.md)
 - [UpdateAdaptiveTriggerRequest](docs/UpdateAdaptiveTriggerRequest.md)
 - [UpdatePhaseStatusInput](docs/UpdatePhaseStatusInput.md)
 - [UpdateReleasePipelineInput](docs/UpdateReleasePipelineInput.md)
 - [UpsertContextKindPayload](docs/UpsertContextKindPayload.md)
 - [UpsertFlagDefaultsPayload](docs/UpsertFlagDefaultsPayload.md)
 - [UpsertPayloadRep](docs/UpsertPayloadRep.md)
 - [UpsertResponseRep](docs/UpsertResponseRep.md)
 - [UrlPost](docs/UrlPost.md)
 - [User](docs/User.md)
 - [UserFlagSetting](docs/UserFlagSetting.md)
 - [UserFlagSettings](docs/UserFlagSettings.md)
 - [UserRecord](docs/UserRecord.md)
 - [UserSegment](docs/UserSegment.md)
 - [UserSegmentRule](docs/UserSegmentRule.md)
 - [UserSegments](docs/UserSegments.md)
 - [Users](docs/Users.md)
 - [UsersRep](docs/UsersRep.md)
 - [ValidationFailedErrorRep](docs/ValidationFailedErrorRep.md)
 - [ValuePut](docs/ValuePut.md)
 - [Variation](docs/Variation.md)
 - [VariationAdaptiveTriggerInstruction](docs/VariationAdaptiveTriggerInstruction.md)
 - [VariationEvalSummary](docs/VariationEvalSummary.md)
 - [VariationOrRolloutRep](docs/VariationOrRolloutRep.md)
 - [VariationSkill](docs/VariationSkill.md)
 - [VariationSkillPost](docs/VariationSkillPost.md)
 - [VariationSummary](docs/VariationSummary.md)
 - [VariationTool](docs/VariationTool.md)
 - [VariationToolPost](docs/VariationToolPost.md)
 - [VersionsRep](docs/VersionsRep.md)
 - [View](docs/View.md)
 - [ViewLinkRequest](docs/ViewLinkRequest.md)
 - [ViewLinkRequestFilter](docs/ViewLinkRequestFilter.md)
 - [ViewLinkRequestKeys](docs/ViewLinkRequestKeys.md)
 - [ViewLinkRequestSegmentIdentifier](docs/ViewLinkRequestSegmentIdentifier.md)
 - [ViewLinkRequestSegmentIdentifiers](docs/ViewLinkRequestSegmentIdentifiers.md)
 - [ViewLinkedResource](docs/ViewLinkedResource.md)
 - [ViewLinkedResourceDetails](docs/ViewLinkedResourceDetails.md)
 - [ViewLinkedResources](docs/ViewLinkedResources.md)
 - [ViewPatch](docs/ViewPatch.md)
 - [ViewPost](docs/ViewPost.md)
 - [ViewResourceSummary](docs/ViewResourceSummary.md)
 - [ViewSummary](docs/ViewSummary.md)
 - [Views](docs/Views.md)
 - [ViewsAccess](docs/ViewsAccess.md)
 - [ViewsAccessAllowedReason](docs/ViewsAccessAllowedReason.md)
 - [ViewsAccessAllowedRep](docs/ViewsAccessAllowedRep.md)
 - [ViewsAccessDenied](docs/ViewsAccessDenied.md)
 - [ViewsAccessDeniedReason](docs/ViewsAccessDeniedReason.md)
 - [ViewsAccessRep](docs/ViewsAccessRep.md)
 - [ViewsLink](docs/ViewsLink.md)
 - [ViewsMaintainerMember](docs/ViewsMaintainerMember.md)
 - [ViewsMaintainerTeam](docs/ViewsMaintainerTeam.md)
 - [ViewsMemberSummary](docs/ViewsMemberSummary.md)
 - [ViewsMemberTeamSummaryRep](docs/ViewsMemberTeamSummaryRep.md)
 - [ViewsPaginatedLinks](docs/ViewsPaginatedLinks.md)
 - [ViewsSelfLink](docs/ViewsSelfLink.md)
 - [WarehouseDestinationSetupScriptRep](docs/WarehouseDestinationSetupScriptRep.md)
 - [WarehouseSetupScriptPostBody](docs/WarehouseSetupScriptPostBody.md)
 - [Webhook](docs/Webhook.md)
 - [WebhookPost](docs/WebhookPost.md)
 - [Webhooks](docs/Webhooks.md)
 - [WeightedVariation](docs/WeightedVariation.md)
 - [WorkflowTemplateMetadata](docs/WorkflowTemplateMetadata.md)
 - [WorkflowTemplateOutput](docs/WorkflowTemplateOutput.md)
 - [WorkflowTemplateParameter](docs/WorkflowTemplateParameter.md)
 - [WorkflowTemplatesListingOutputRep](docs/WorkflowTemplatesListingOutputRep.md)


## Documentation For Authorization


Authentication schemes defined for the API:
### ApiKey

- **Type**: API key
- **API key parameter name**: Authorization
- **Location**: HTTP header

Note, each API key must be added to a map of `map[string]APIKey` where the key is: ApiKey and passed in as the auth context for each request.

Example

```go
auth := context.WithValue(
		context.Background(),
		ldapi.ContextAPIKeys,
		map[string]ldapi.APIKey{
			"ApiKey": {Key: "API_KEY_STRING"},
		},
	)
r, err := client.Service.Operation(auth, args)
```


## Documentation for Utility Methods

Due to the fact that model structure members are all pointers, this package contains
a number of utility functions to easily obtain pointers to values of basic types.
Each of these functions takes a value of the given basic type and returns a pointer to it:

* `PtrBool`
* `PtrInt`
* `PtrInt32`
* `PtrInt64`
* `PtrFloat`
* `PtrFloat32`
* `PtrFloat64`
* `PtrString`
* `PtrTime`

## Author

support@launchdarkly.com

## Sample Code

```go
package main

import (
	"context"
	"fmt"
	"os"

	ldapi "github.com/launchdarkly/api-client-go"
)

func main() {
	apiKey := os.Getenv("LD_API_KEY")
	if apiKey == "" {
		panic("LD_API_KEY env var was empty!")
	}
	client := ldapi.NewAPIClient(ldapi.NewConfiguration())

	auth := make(map[string]ldapi.APIKey)
	auth["ApiKey"] = ldapi.APIKey{
		Key: apiKey,
	}

	ctx := context.WithValue(context.Background(), ldapi.ContextAPIKeys, auth)

	flagName := "Test Flag Go"
	flagKey := "test-go"
	// Create a multi-variate feature flag
	valOneVal := []int{1, 2}
	valOne := map[string]interface{}{"one": valOneVal}
	valTwoVal := []int{4, 5}
	valTwo := map[string]interface{}{"two": valTwoVal}

	body := ldapi.FeatureFlagBody{
		Name: flagName,
		Key:  flagKey,
		Variations: []ldapi.Variation{
			{Value: &valOne},
			{Value: &valTwo},
		},
	}
	flag, resp, err := client.FeatureFlagsApi.PostFeatureFlag(ctx, "openapi").FeatureFlagBody(body).Execute()
	if err != nil {
		if resp.StatusCode != 409 {
			panic(fmt.Errorf("create failed: %s", resp))
		} else {
			if _, err := client.FeatureFlagsApi.DeleteFeatureFlag(ctx, "openapi", body.Key).Execute(); err != nil {
				panic(fmt.Errorf("delete failed: %s", resp))
			}
			flag, _, err = client.FeatureFlagsApi.PostFeatureFlag(ctx, "openapi").FeatureFlagBody(body).Execute()
			if err != nil {
				panic(fmt.Errorf("create failed: %s", resp))
			}
		}
	}
	fmt.Printf("Created flag: %+v\n", flag)
	// Clean up new flag
	defer func() {
		if _, err := client.FeatureFlagsApi.DeleteFeatureFlag(ctx, "openapi", body.Key).Execute(); err != nil {
			panic(fmt.Errorf("delete failed: %s", resp))
		}
	}()
}
```
