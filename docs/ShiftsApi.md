# chickenstats_api.ShiftsApi

All URIs are relative to *https://api.chickenstats.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**read_shifts**](ShiftsApi.md#read_shifts) | **GET** /api/v1/chicken_nhl/shifts | Shifts
[**read_shifts_game_ids**](ShiftsApi.md#read_shifts_game_ids) | **GET** /api/v1/chicken_nhl/shifts/game_ids | Game IDs with shifts


# **read_shifts**
> ShiftsResponse read_shifts(limit=limit, offset=offset, after=after, with_total=with_total, fields=fields, season=season, sessions=sessions, game_id=game_id, api_id=api_id, team=team, period=period, include=include)

Shifts

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import chickenstats_api
from chickenstats_api.models.shifts_response import ShiftsResponse
from chickenstats_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.chickenstats.com
# See configuration.py for a list of all supported configuration parameters.
configuration = chickenstats_api.Configuration(
    host = "https://api.chickenstats.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with chickenstats_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = chickenstats_api.ShiftsApi(api_client)
    limit = 56 # int | Rows per page. When omitted, 10,000 or your tier's maximum, whichever is smaller; the response's `limit` says which. A value over your tier's maximum is refused with a 400. (optional)
    offset = 0 # int | Rows to skip. At most 10,000,000; past that, narrow the query with a filter such as season or game_id. (optional) (default to 0)
    after = 'after_example' # str | Cursor from the previous page's `next_cursor`. Reads the rows after it, in the same order, at the cost of one page however deep it is: use it instead of a large `offset`. Send the same filters with it. Not combined with `offset`; `total` is -1 on a cursor page. (optional)
    with_total = True # bool | Include the exact total row count. Set false on broad queries: the count scans every matching row, which on a season-wide filter costs far more than the page itself. `total` is then -1 and `has_next` still works. (optional) (default to True)
    fields = ['fields_example'] # List[str] | Columns to return, repeated or comma-separated: `fields=game_id&fields=event` or `fields=game_id,event`. Leave it out for every column. Names are the columns of this endpoint's rows; an unknown one is a 422. Play-by-play's game_id and id come back too, and `include` still adds its record. (optional)
    season = [56] # List[int] | Seasons, as 8-digit numbers: 20232024 is 2023-24. (optional)
    sessions = ['sessions_example'] # List[str] | R for the regular season, P for the playoffs. Leave it out for both. (optional)
    game_id = [56] # List[int] | NHL game IDs, such as 2023020001. (optional)
    api_id = [56] # List[int] | NHL API player IDs, such as 8476887. (optional)
    team = ['team_example'] # List[str] | Three-letter team codes, such as NSH. (optional)
    period = [56] # List[int] | Periods, such as 1, 2 or 3. 4 and up are overtime. (optional)
    include = ['include_example'] # List[str] | Records to add to each row, repeated or comma-separated. `include=player` adds the player's columns, such as shoots, birth_date and height, and `include=game` the game's, such as home_team, start_time and venue, flat on the row. Where the row already has a column, such as position, season or game_id, the row's value wins. Rows carry the player's name in `player` and the game's `game_date` without it. (optional)

    try:
        # Shifts
        api_response = api_instance.read_shifts(limit=limit, offset=offset, after=after, with_total=with_total, fields=fields, season=season, sessions=sessions, game_id=game_id, api_id=api_id, team=team, period=period, include=include)
        print("The response of ShiftsApi->read_shifts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ShiftsApi->read_shifts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Rows per page. When omitted, 10,000 or your tier&#39;s maximum, whichever is smaller; the response&#39;s &#x60;limit&#x60; says which. A value over your tier&#39;s maximum is refused with a 400. | [optional] 
 **offset** | **int**| Rows to skip. At most 10,000,000; past that, narrow the query with a filter such as season or game_id. | [optional] [default to 0]
 **after** | **str**| Cursor from the previous page&#39;s &#x60;next_cursor&#x60;. Reads the rows after it, in the same order, at the cost of one page however deep it is: use it instead of a large &#x60;offset&#x60;. Send the same filters with it. Not combined with &#x60;offset&#x60;; &#x60;total&#x60; is -1 on a cursor page. | [optional] 
 **with_total** | **bool**| Include the exact total row count. Set false on broad queries: the count scans every matching row, which on a season-wide filter costs far more than the page itself. &#x60;total&#x60; is then -1 and &#x60;has_next&#x60; still works. | [optional] [default to True]
 **fields** | [**List[str]**](str.md)| Columns to return, repeated or comma-separated: &#x60;fields&#x3D;game_id&amp;fields&#x3D;event&#x60; or &#x60;fields&#x3D;game_id,event&#x60;. Leave it out for every column. Names are the columns of this endpoint&#39;s rows; an unknown one is a 422. Play-by-play&#39;s game_id and id come back too, and &#x60;include&#x60; still adds its record. | [optional] 
 **season** | [**List[int]**](int.md)| Seasons, as 8-digit numbers: 20232024 is 2023-24. | [optional] 
 **sessions** | [**List[str]**](str.md)| R for the regular season, P for the playoffs. Leave it out for both. | [optional] 
 **game_id** | [**List[int]**](int.md)| NHL game IDs, such as 2023020001. | [optional] 
 **api_id** | [**List[int]**](int.md)| NHL API player IDs, such as 8476887. | [optional] 
 **team** | [**List[str]**](str.md)| Three-letter team codes, such as NSH. | [optional] 
 **period** | [**List[int]**](int.md)| Periods, such as 1, 2 or 3. 4 and up are overtime. | [optional] 
 **include** | [**List[str]**](str.md)| Records to add to each row, repeated or comma-separated. &#x60;include&#x3D;player&#x60; adds the player&#39;s columns, such as shoots, birth_date and height, and &#x60;include&#x3D;game&#x60; the game&#39;s, such as home_team, start_time and venue, flat on the row. Where the row already has a column, such as position, season or game_id, the row&#39;s value wins. Rows carry the player&#39;s name in &#x60;player&#x60; and the game&#39;s &#x60;game_date&#x60; without it. | [optional] 

### Return type

[**ShiftsResponse**](ShiftsResponse.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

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

# **read_shifts_game_ids**
> IdsResponse read_shifts_game_ids(limit=limit, offset=offset, after=after, with_total=with_total, season=season, sessions=sessions)

Game IDs with shifts

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import chickenstats_api
from chickenstats_api.models.ids_response import IdsResponse
from chickenstats_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.chickenstats.com
# See configuration.py for a list of all supported configuration parameters.
configuration = chickenstats_api.Configuration(
    host = "https://api.chickenstats.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with chickenstats_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = chickenstats_api.ShiftsApi(api_client)
    limit = 56 # int | Rows per page. When omitted, 10,000 or your tier's maximum, whichever is smaller; the response's `limit` says which. A value over your tier's maximum is refused with a 400. (optional)
    offset = 0 # int | Rows to skip. At most 10,000,000; past that, narrow the query with a filter such as season or game_id. (optional) (default to 0)
    after = 'after_example' # str | Cursor from the previous page's `next_cursor`. Reads the rows after it, in the same order, at the cost of one page however deep it is: use it instead of a large `offset`. Send the same filters with it. Not combined with `offset`; `total` is -1 on a cursor page. (optional)
    with_total = True # bool | Include the exact total row count. Set false on broad queries: the count scans every matching row, which on a season-wide filter costs far more than the page itself. `total` is then -1 and `has_next` still works. (optional) (default to True)
    season = [56] # List[int] | Seasons, as 8-digit numbers: 20232024 is 2023-24. (optional)
    sessions = ['sessions_example'] # List[str] | R for the regular season, P for the playoffs. Leave it out for both. (optional)

    try:
        # Game IDs with shifts
        api_response = api_instance.read_shifts_game_ids(limit=limit, offset=offset, after=after, with_total=with_total, season=season, sessions=sessions)
        print("The response of ShiftsApi->read_shifts_game_ids:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ShiftsApi->read_shifts_game_ids: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Rows per page. When omitted, 10,000 or your tier&#39;s maximum, whichever is smaller; the response&#39;s &#x60;limit&#x60; says which. A value over your tier&#39;s maximum is refused with a 400. | [optional] 
 **offset** | **int**| Rows to skip. At most 10,000,000; past that, narrow the query with a filter such as season or game_id. | [optional] [default to 0]
 **after** | **str**| Cursor from the previous page&#39;s &#x60;next_cursor&#x60;. Reads the rows after it, in the same order, at the cost of one page however deep it is: use it instead of a large &#x60;offset&#x60;. Send the same filters with it. Not combined with &#x60;offset&#x60;; &#x60;total&#x60; is -1 on a cursor page. | [optional] 
 **with_total** | **bool**| Include the exact total row count. Set false on broad queries: the count scans every matching row, which on a season-wide filter costs far more than the page itself. &#x60;total&#x60; is then -1 and &#x60;has_next&#x60; still works. | [optional] [default to True]
 **season** | [**List[int]**](int.md)| Seasons, as 8-digit numbers: 20232024 is 2023-24. | [optional] 
 **sessions** | [**List[str]**](str.md)| R for the regular season, P for the playoffs. Leave it out for both. | [optional] 

### Return type

[**IdsResponse**](IdsResponse.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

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

