# chickenstats_api.StandingsApi

All URIs are relative to *https://api.chickenstats.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**read_standings**](StandingsApi.md#read_standings) | **GET** /api/v1/chicken_nhl/standings | Standings


# **read_standings**
> StandingsResponse read_standings(season=season, team=team)

Standings

### Example


```python
import chickenstats_api
from chickenstats_api.models.standings_response import StandingsResponse
from chickenstats_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.chickenstats.com
# See configuration.py for a list of all supported configuration parameters.
configuration = chickenstats_api.Configuration(
    host = "https://api.chickenstats.com"
)


# Enter a context with an instance of the API client
with chickenstats_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = chickenstats_api.StandingsApi(api_client)
    season = [56] # List[int] | Seasons, as 8-digit numbers: 20232024 is 2023-24. (optional)
    team = ['team_example'] # List[str] | Three-letter team codes, such as NSH. (optional)

    try:
        # Standings
        api_response = api_instance.read_standings(season=season, team=team)
        print("The response of StandingsApi->read_standings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StandingsApi->read_standings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **season** | [**List[int]**](int.md)| Seasons, as 8-digit numbers: 20232024 is 2023-24. | [optional] 
 **team** | [**List[str]**](str.md)| Three-letter team codes, such as NSH. | [optional] 

### Return type

[**StandingsResponse**](StandingsResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | No token, or an expired or revoked one. code is not_authenticated or invalid_token; token_expired (refresh); token_revoked or no_account (sign in again); recent_sign_in_required (sign in again for this change); or named_token_expired or named_token_revoked (make a new API token). error_description repeats the token codes. |  -  |
**400** | limit_exceeded: &#x60;limit&#x60; is over the maximum rows per request, which the message names. cursor_with_offset or invalid_cursor: a bad &#x60;after&#x60;. |  -  |
**403** | Your tier doesn&#39;t include this: tier_season_not_allowed, tier_players_not_allowed, tier_live_not_allowed, tier_gar_not_allowed or tier_pbp_files_not_allowed. Or email_not_verified, or account_disabled. |  -  |
**422** | validation_error, with FastAPI&#39;s list of problems as detail. query_too_broad: name a season, game_id or player. unknown_fields: a &#x60;fields&#x60; column the rows don&#39;t have. |  -  |
**429** | rate_limited: wait for Retry-After. quota_exceeded: the monthly allowance is spent until next month, or an upgrade. |  -  |
**4XX** | A client error. See &#x60;code&#x60;. |  -  |
**5XX** | A server error: internal_error, server_busy, query_timeout, auth_unavailable or service_unavailable. Quote the request_id if you report it. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

