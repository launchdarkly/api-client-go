# \ContextsBetaApi

All URIs are relative to *https://app.launchdarkly.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteContext**](ContextsBetaApi.md#DeleteContext) | **Delete** /api/v2/projects/{projectKey}/environments/{environmentKey}/contexts/{kind}/{key} | Delete context



## DeleteContext

> DeleteContext(ctx, projectKey, environmentKey, kind, key).Execute()

Delete context



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/launchdarkly/api-client-go"
)

func main() {
	projectKey := "projectKey_example" // string | The project key
	environmentKey := "environmentKey_example" // string | The environment key
	kind := "kind_example" // string | The context kind. Multi-contexts are not stored, so delete each single context.
	key := "key_example" // string | The context key

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ContextsBetaApi.DeleteContext(context.Background(), projectKey, environmentKey, kind, key).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ContextsBetaApi.DeleteContext``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectKey** | **string** | The project key | 
**environmentKey** | **string** | The environment key | 
**kind** | **string** | The context kind. Multi-contexts are not stored, so delete each single context. | 
**key** | **string** | The context key | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteContextRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------





### Return type

 (empty response body)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

