# chickenstats_api.PlayByPlayApi

All URIs are relative to *https://api.chickenstats.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**read_pbp**](PlayByPlayApi.md#read_pbp) | **GET** /api/v1/chicken_nhl/play_by_play | Play-by-play
[**read_pbp_file**](PlayByPlayApi.md#read_pbp_file) | **GET** /api/v1/chicken_nhl/play_by_play/files/{season} | Season play-by-play file
[**read_pbp_game_ids**](PlayByPlayApi.md#read_pbp_game_ids) | **GET** /api/v1/chicken_nhl/play_by_play/game_ids | Game IDs with play-by-play
[**read_pbp_play_ids**](PlayByPlayApi.md#read_pbp_play_ids) | **GET** /api/v1/chicken_nhl/play_by_play/play_ids | Play IDs


# **read_pbp**
> PbpResponse read_pbp(limit=limit, offset=offset, after=after, with_total=with_total, fields=fields, season=season, sessions=sessions, game_id=game_id, play_id=play_id, event=event, player_1=player_1, player_1_api_id=player_1_api_id, goalie=goalie, goalie_api_id=goalie_api_id, event_team=event_team, opp_team=opp_team, strength_state=strength_state, include=include)

Play-by-play

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import chickenstats_api
from chickenstats_api.models.pbp_response import PbpResponse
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
    api_instance = chickenstats_api.PlayByPlayApi(api_client)
    limit = 56 # int | Rows per page. When omitted, 10,000 or your tier's maximum, whichever is smaller; the response's `limit` says which. A value over your tier's maximum is refused with a 400. (optional)
    offset = 0 # int | Rows to skip. At most 10,000,000; past that, narrow the query with a filter such as season or game_id. (optional) (default to 0)
    after = 'after_example' # str | Cursor from the previous page's `next_cursor`. Reads the rows after it, in the same order, at the cost of one page however deep it is: use it instead of a large `offset`. Send the same filters with it. Not combined with `offset`; `total` is -1 on a cursor page. (optional)
    with_total = True # bool | Include the exact total row count. Set false on broad queries: the count scans every matching row, which on a season-wide filter costs far more than the page itself. `total` is then -1 and `has_next` still works. (optional) (default to True)
    fields = ['fields_example'] # List[str] | Columns to return, repeated or comma-separated: `fields=game_id&fields=event` or `fields=game_id,event`. Leave it out for every column. Names are the columns of this endpoint's rows; an unknown one is a 422. Play-by-play's game_id and id come back too, and `include` still adds its record. (optional)
    season = [56] # List[int] | Seasons, as 8-digit numbers: 20232024 is 2023-24. (optional)
    sessions = ['sessions_example'] # List[str] | R for the regular season, P for the playoffs. Leave it out for both. (optional)
    game_id = [56] # List[int] | NHL game IDs, such as 2023020001. (optional)
    play_id = [56] # List[int] | Play IDs, the game ID then event_idx: 20230200010012. (optional)
    event = ['event_example'] # List[str] | Event types, such as GOAL, SHOT or FAC. (optional)
    player_1 = ['player_1_example'] # List[str] | Names of the player who made the event, in any case. (optional)
    player_1_api_id = [56] # List[int] | NHL API IDs of the player who made the event. (optional)
    goalie = ['goalie_example'] # List[str] | Names of the goalie the event was against, in any case. (optional)
    goalie_api_id = [56] # List[int] | NHL API IDs of the goalie the event was against. (optional)
    event_team = ['event_team_example'] # List[str] | Three-letter codes of the team the event is for, such as NSH. (optional)
    opp_team = ['opp_team_example'] # List[str] | Opponents' three-letter team codes, such as TBL. (optional)
    strength_state = ['strength_state_example'] # List[str] | Strength states, such as 5v5 or 5v4, with the row's own team first. E is an empty net. (optional)
    include = ['include_example'] # List[str] | Records to add to each row, repeated or comma-separated. `include=player` adds the player's columns, such as shoots, birth_date and height, and `include=game` the game's, such as home_team, start_time and venue, flat on the row. Where the row already has a column, such as position, season or game_id, the row's value wins. Rows carry the player's name in `player` and the game's `game_date` without it. (optional)

    try:
        # Play-by-play
        api_response = api_instance.read_pbp(limit=limit, offset=offset, after=after, with_total=with_total, fields=fields, season=season, sessions=sessions, game_id=game_id, play_id=play_id, event=event, player_1=player_1, player_1_api_id=player_1_api_id, goalie=goalie, goalie_api_id=goalie_api_id, event_team=event_team, opp_team=opp_team, strength_state=strength_state, include=include)
        print("The response of PlayByPlayApi->read_pbp:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlayByPlayApi->read_pbp: %s\n" % e)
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
 **play_id** | [**List[int]**](int.md)| Play IDs, the game ID then event_idx: 20230200010012. | [optional] 
 **event** | [**List[str]**](str.md)| Event types, such as GOAL, SHOT or FAC. | [optional] 
 **player_1** | [**List[str]**](str.md)| Names of the player who made the event, in any case. | [optional] 
 **player_1_api_id** | [**List[int]**](int.md)| NHL API IDs of the player who made the event. | [optional] 
 **goalie** | [**List[str]**](str.md)| Names of the goalie the event was against, in any case. | [optional] 
 **goalie_api_id** | [**List[int]**](int.md)| NHL API IDs of the goalie the event was against. | [optional] 
 **event_team** | [**List[str]**](str.md)| Three-letter codes of the team the event is for, such as NSH. | [optional] 
 **opp_team** | [**List[str]**](str.md)| Opponents&#39; three-letter team codes, such as TBL. | [optional] 
 **strength_state** | [**List[str]**](str.md)| Strength states, such as 5v5 or 5v4, with the row&#39;s own team first. E is an empty net. | [optional] 
 **include** | [**List[str]**](str.md)| Records to add to each row, repeated or comma-separated. &#x60;include&#x3D;player&#x60; adds the player&#39;s columns, such as shoots, birth_date and height, and &#x60;include&#x3D;game&#x60; the game&#39;s, such as home_team, start_time and venue, flat on the row. Where the row already has a column, such as position, season or game_id, the row&#39;s value wins. Rows carry the player&#39;s name in &#x60;player&#x60; and the game&#39;s &#x60;game_date&#x60; without it. | [optional] 

### Return type

[**PbpResponse**](PbpResponse.md)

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

# **read_pbp_file**
> PbpFile read_pbp_file(season)

Season play-by-play file

A link to download a whole season of play-by-play as one parquet file, for the pro and elite tiers.

- The `url` works for 15 minutes; ask again for a fresh one.
- Each call counts as 100 requests against the monthly quota.
- The file's columns are exactly the rows of `/play_by_play`, in the same order and with the same names, ordered by `game_id` then `id`, compressed with zstd.
- `rows`, `bytes` and `updated_at` describe the file the URL points to. It's rewritten whenever the season's play-by-play changes.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import chickenstats_api
from chickenstats_api.models.pbp_file import PbpFile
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
    api_instance = chickenstats_api.PlayByPlayApi(api_client)
    season = 56 # int | 

    try:
        # Season play-by-play file
        api_response = api_instance.read_pbp_file(season)
        print("The response of PlayByPlayApi->read_pbp_file:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlayByPlayApi->read_pbp_file: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **season** | **int**|  | 

### Return type

[**PbpFile**](PbpFile.md)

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
**404** | game_not_found, player_not_found or pbp_file_not_found. |  -  |
**4XX** | A client error. See &#x60;code&#x60;. |  -  |
**5XX** | A server error: internal_error, server_busy, query_timeout, auth_unavailable or service_unavailable. Quote the request_id if you report it. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **read_pbp_game_ids**
> IdsResponse read_pbp_game_ids(limit=limit, offset=offset, after=after, with_total=with_total, season=season, sessions=sessions)

Game IDs with play-by-play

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
    api_instance = chickenstats_api.PlayByPlayApi(api_client)
    limit = 56 # int | Rows per page. When omitted, 10,000 or your tier's maximum, whichever is smaller; the response's `limit` says which. A value over your tier's maximum is refused with a 400. (optional)
    offset = 0 # int | Rows to skip. At most 10,000,000; past that, narrow the query with a filter such as season or game_id. (optional) (default to 0)
    after = 'after_example' # str | Cursor from the previous page's `next_cursor`. Reads the rows after it, in the same order, at the cost of one page however deep it is: use it instead of a large `offset`. Send the same filters with it. Not combined with `offset`; `total` is -1 on a cursor page. (optional)
    with_total = True # bool | Include the exact total row count. Set false on broad queries: the count scans every matching row, which on a season-wide filter costs far more than the page itself. `total` is then -1 and `has_next` still works. (optional) (default to True)
    season = [56] # List[int] | Seasons, as 8-digit numbers: 20232024 is 2023-24. (optional)
    sessions = ['sessions_example'] # List[str] | R for the regular season, P for the playoffs. Leave it out for both. (optional)

    try:
        # Game IDs with play-by-play
        api_response = api_instance.read_pbp_game_ids(limit=limit, offset=offset, after=after, with_total=with_total, season=season, sessions=sessions)
        print("The response of PlayByPlayApi->read_pbp_game_ids:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlayByPlayApi->read_pbp_game_ids: %s\n" % e)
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

# **read_pbp_play_ids**
> IdsResponse read_pbp_play_ids(limit=limit, offset=offset, after=after, with_total=with_total, season=season, sessions=sessions, game_id=game_id)

Play IDs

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
    api_instance = chickenstats_api.PlayByPlayApi(api_client)
    limit = 56 # int | Rows per page. When omitted, 10,000 or your tier's maximum, whichever is smaller; the response's `limit` says which. A value over your tier's maximum is refused with a 400. (optional)
    offset = 0 # int | Rows to skip. At most 10,000,000; past that, narrow the query with a filter such as season or game_id. (optional) (default to 0)
    after = 'after_example' # str | Cursor from the previous page's `next_cursor`. Reads the rows after it, in the same order, at the cost of one page however deep it is: use it instead of a large `offset`. Send the same filters with it. Not combined with `offset`; `total` is -1 on a cursor page. (optional)
    with_total = True # bool | Include the exact total row count. Set false on broad queries: the count scans every matching row, which on a season-wide filter costs far more than the page itself. `total` is then -1 and `has_next` still works. (optional) (default to True)
    season = [56] # List[int] | Seasons, as 8-digit numbers: 20232024 is 2023-24. (optional)
    sessions = ['sessions_example'] # List[str] | R for the regular season, P for the playoffs. Leave it out for both. (optional)
    game_id = [56] # List[int] | NHL game IDs, such as 2023020001. (optional)

    try:
        # Play IDs
        api_response = api_instance.read_pbp_play_ids(limit=limit, offset=offset, after=after, with_total=with_total, season=season, sessions=sessions, game_id=game_id)
        print("The response of PlayByPlayApi->read_pbp_play_ids:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PlayByPlayApi->read_pbp_play_ids: %s\n" % e)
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
 **game_id** | [**List[int]**](int.md)| NHL game IDs, such as 2023020001. | [optional] 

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

