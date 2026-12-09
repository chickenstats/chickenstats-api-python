# chickenstats_api.StatsApi

All URIs are relative to *https://api.chickenstats.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**read_game_stats**](StatsApi.md#read_game_stats) | **GET** /api/v1/chicken_nhl/stats/game | Skater stats by game
[**read_season_stats**](StatsApi.md#read_season_stats) | **GET** /api/v1/chicken_nhl/stats/season | Skater stats by season
[**read_stats_game_ids**](StatsApi.md#read_stats_game_ids) | **GET** /api/v1/chicken_nhl/stats/game_ids | Game IDs with skater stats


# **read_game_stats**
> StatsGameResponse read_game_stats(limit=limit, offset=offset, after=after, with_total=with_total, fields=fields, season=season, sessions=sessions, game_id=game_id, level=level, player=player, api_id=api_id, eh_id=eh_id, team=team, opp_team=opp_team, strength_state=strength_state, score_state=score_state, teammates=teammates, opposition=opposition, include=include)

Skater stats by game

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import chickenstats_api
from chickenstats_api.models.stats_game_response import StatsGameResponse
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
    api_instance = chickenstats_api.StatsApi(api_client)
    limit = 56 # int | Rows per page. When omitted, 10,000 or your tier's maximum, whichever is smaller; the response's `limit` says which. A value over your tier's maximum is refused with a 400. (optional)
    offset = 0 # int | Rows to skip. At most 10,000,000; past that, narrow the query with a filter such as season or game_id. (optional) (default to 0)
    after = 'after_example' # str | Cursor from the previous page's `next_cursor`. Reads the rows after it, in the same order, at the cost of one page however deep it is: use it instead of a large `offset`. Send the same filters with it. Not combined with `offset`; `total` is -1 on a cursor page. (optional)
    with_total = True # bool | Include the exact total row count. Set false on broad queries: the count scans every matching row, which on a season-wide filter costs far more than the page itself. `total` is then -1 and `has_next` still works. (optional) (default to True)
    fields = ['fields_example'] # List[str] | Columns to return, repeated or comma-separated: `fields=game_id&fields=event` or `fields=game_id,event`. Leave it out for every column. Names are the columns of this endpoint's rows; an unknown one is a 422. Play-by-play's game_id and id come back too, and `include` still adds its record. (optional)
    season = [56] # List[int] | Seasons, as 8-digit numbers: 20232024 is 2023-24. (optional)
    sessions = ['sessions_example'] # List[str] | R for the regular season, P for the playoffs. Leave it out for both. (optional)
    game_id = [56] # List[int] | NHL game IDs, such as 2023020001. (optional)
    level = 'level_example' # str | game for one row per game, period for one per period. (optional)
    player = ['player_example'] # List[str] | Player names, such as FILIP FORSBERG, in any case. (optional)
    api_id = [56] # List[int] | NHL API player IDs, such as 8476887. (optional)
    eh_id = ['eh_id_example'] # List[str] | Evolving Hockey player IDs, such as FILIP.FORSBERG. (optional)
    team = ['team_example'] # List[str] | Three-letter team codes, such as NSH. (optional)
    opp_team = ['opp_team_example'] # List[str] | Opponents' three-letter team codes, such as TBL. (optional)
    strength_state = ['strength_state_example'] # List[str] | Strength states, such as 5v5 or 5v4, with the row's own team first. E is an empty net. (optional)
    score_state = False # bool | Split rows by the score, such as 2v1 for a one-goal lead, with the row's own team first. (optional) (default to False)
    teammates = False # bool | Split rows by the forwards, defense and goalie on the ice with the player. (optional) (default to False)
    opposition = False # bool | Split rows by the opposing forwards, defense and goalie on the ice. (optional) (default to False)
    include = ['include_example'] # List[str] | Records to add to each row, repeated or comma-separated. `include=player` adds the player's columns, such as shoots, birth_date and height, and `include=game` the game's, such as home_team, start_time and venue, flat on the row. Where the row already has a column, such as position, season or game_id, the row's value wins. Rows carry the player's name in `player` and the game's `game_date` without it. (optional)

    try:
        # Skater stats by game
        api_response = api_instance.read_game_stats(limit=limit, offset=offset, after=after, with_total=with_total, fields=fields, season=season, sessions=sessions, game_id=game_id, level=level, player=player, api_id=api_id, eh_id=eh_id, team=team, opp_team=opp_team, strength_state=strength_state, score_state=score_state, teammates=teammates, opposition=opposition, include=include)
        print("The response of StatsApi->read_game_stats:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StatsApi->read_game_stats: %s\n" % e)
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
 **level** | **str**| game for one row per game, period for one per period. | [optional] 
 **player** | [**List[str]**](str.md)| Player names, such as FILIP FORSBERG, in any case. | [optional] 
 **api_id** | [**List[int]**](int.md)| NHL API player IDs, such as 8476887. | [optional] 
 **eh_id** | [**List[str]**](str.md)| Evolving Hockey player IDs, such as FILIP.FORSBERG. | [optional] 
 **team** | [**List[str]**](str.md)| Three-letter team codes, such as NSH. | [optional] 
 **opp_team** | [**List[str]**](str.md)| Opponents&#39; three-letter team codes, such as TBL. | [optional] 
 **strength_state** | [**List[str]**](str.md)| Strength states, such as 5v5 or 5v4, with the row&#39;s own team first. E is an empty net. | [optional] 
 **score_state** | **bool**| Split rows by the score, such as 2v1 for a one-goal lead, with the row&#39;s own team first. | [optional] [default to False]
 **teammates** | **bool**| Split rows by the forwards, defense and goalie on the ice with the player. | [optional] [default to False]
 **opposition** | **bool**| Split rows by the opposing forwards, defense and goalie on the ice. | [optional] [default to False]
 **include** | [**List[str]**](str.md)| Records to add to each row, repeated or comma-separated. &#x60;include&#x3D;player&#x60; adds the player&#39;s columns, such as shoots, birth_date and height, and &#x60;include&#x3D;game&#x60; the game&#39;s, such as home_team, start_time and venue, flat on the row. Where the row already has a column, such as position, season or game_id, the row&#39;s value wins. Rows carry the player&#39;s name in &#x60;player&#x60; and the game&#39;s &#x60;game_date&#x60; without it. | [optional] 

### Return type

[**StatsGameResponse**](StatsGameResponse.md)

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

# **read_season_stats**
> StatsSeasonResponse read_season_stats(limit=limit, offset=offset, after=after, with_total=with_total, fields=fields, season=season, sessions=sessions, player=player, api_id=api_id, eh_id=eh_id, team=team, opp_team=opp_team, strength_state=strength_state, score_state=score_state, teammates=teammates, opposition=opposition, include=include)

Skater stats by season

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import chickenstats_api
from chickenstats_api.models.stats_season_response import StatsSeasonResponse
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
    api_instance = chickenstats_api.StatsApi(api_client)
    limit = 56 # int | Rows per page. When omitted, 10,000 or your tier's maximum, whichever is smaller; the response's `limit` says which. A value over your tier's maximum is refused with a 400. (optional)
    offset = 0 # int | Rows to skip. At most 10,000,000; past that, narrow the query with a filter such as season or game_id. (optional) (default to 0)
    after = 'after_example' # str | Cursor from the previous page's `next_cursor`. Reads the rows after it, in the same order, at the cost of one page however deep it is: use it instead of a large `offset`. Send the same filters with it. Not combined with `offset`; `total` is -1 on a cursor page. (optional)
    with_total = True # bool | Include the exact total row count. Set false on broad queries: the count scans every matching row, which on a season-wide filter costs far more than the page itself. `total` is then -1 and `has_next` still works. (optional) (default to True)
    fields = ['fields_example'] # List[str] | Columns to return, repeated or comma-separated: `fields=game_id&fields=event` or `fields=game_id,event`. Leave it out for every column. Names are the columns of this endpoint's rows; an unknown one is a 422. Play-by-play's game_id and id come back too, and `include` still adds its record. (optional)
    season = [56] # List[int] | Seasons, as 8-digit numbers: 20232024 is 2023-24. (optional)
    sessions = ['sessions_example'] # List[str] | R for the regular season, P for the playoffs. Leave it out for both. (optional)
    player = ['player_example'] # List[str] | Player names, such as FILIP FORSBERG, in any case. (optional)
    api_id = [56] # List[int] | NHL API player IDs, such as 8476887. (optional)
    eh_id = ['eh_id_example'] # List[str] | Evolving Hockey player IDs, such as FILIP.FORSBERG. (optional)
    team = ['team_example'] # List[str] | Three-letter team codes, such as NSH. (optional)
    opp_team = ['opp_team_example'] # List[str] | Opponents' three-letter team codes, such as TBL. (optional)
    strength_state = ['strength_state_example'] # List[str] | Strength states, such as 5v5 or 5v4, with the row's own team first. E is an empty net. (optional)
    score_state = False # bool | Split rows by the score, such as 2v1 for a one-goal lead, with the row's own team first. (optional) (default to False)
    teammates = False # bool | Split rows by the forwards, defense and goalie on the ice with the player. (optional) (default to False)
    opposition = False # bool | Split rows by the opposing forwards, defense and goalie on the ice. (optional) (default to False)
    include = ['include_example'] # List[str] | Records to add to each row, repeated or comma-separated. `include=player` adds the player's columns, such as shoots, birth_date and height, and `include=game` the game's, such as home_team, start_time and venue, flat on the row. Where the row already has a column, such as position, season or game_id, the row's value wins. Rows carry the player's name in `player` and the game's `game_date` without it. (optional)

    try:
        # Skater stats by season
        api_response = api_instance.read_season_stats(limit=limit, offset=offset, after=after, with_total=with_total, fields=fields, season=season, sessions=sessions, player=player, api_id=api_id, eh_id=eh_id, team=team, opp_team=opp_team, strength_state=strength_state, score_state=score_state, teammates=teammates, opposition=opposition, include=include)
        print("The response of StatsApi->read_season_stats:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StatsApi->read_season_stats: %s\n" % e)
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
 **player** | [**List[str]**](str.md)| Player names, such as FILIP FORSBERG, in any case. | [optional] 
 **api_id** | [**List[int]**](int.md)| NHL API player IDs, such as 8476887. | [optional] 
 **eh_id** | [**List[str]**](str.md)| Evolving Hockey player IDs, such as FILIP.FORSBERG. | [optional] 
 **team** | [**List[str]**](str.md)| Three-letter team codes, such as NSH. | [optional] 
 **opp_team** | [**List[str]**](str.md)| Opponents&#39; three-letter team codes, such as TBL. | [optional] 
 **strength_state** | [**List[str]**](str.md)| Strength states, such as 5v5 or 5v4, with the row&#39;s own team first. E is an empty net. | [optional] 
 **score_state** | **bool**| Split rows by the score, such as 2v1 for a one-goal lead, with the row&#39;s own team first. | [optional] [default to False]
 **teammates** | **bool**| Split rows by the forwards, defense and goalie on the ice with the player. | [optional] [default to False]
 **opposition** | **bool**| Split rows by the opposing forwards, defense and goalie on the ice. | [optional] [default to False]
 **include** | [**List[str]**](str.md)| Records to add to each row, repeated or comma-separated. &#x60;include&#x3D;player&#x60; adds the player&#39;s columns, such as shoots, birth_date and height, and &#x60;include&#x3D;game&#x60; the game&#39;s, such as home_team, start_time and venue, flat on the row. Where the row already has a column, such as position, season or game_id, the row&#39;s value wins. Rows carry the player&#39;s name in &#x60;player&#x60; and the game&#39;s &#x60;game_date&#x60; without it. | [optional] 

### Return type

[**StatsSeasonResponse**](StatsSeasonResponse.md)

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

# **read_stats_game_ids**
> IdsResponse read_stats_game_ids(limit=limit, offset=offset, after=after, with_total=with_total, season=season, sessions=sessions)

Game IDs with skater stats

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
    api_instance = chickenstats_api.StatsApi(api_client)
    limit = 56 # int | Rows per page. When omitted, 10,000 or your tier's maximum, whichever is smaller; the response's `limit` says which. A value over your tier's maximum is refused with a 400. (optional)
    offset = 0 # int | Rows to skip. At most 10,000,000; past that, narrow the query with a filter such as season or game_id. (optional) (default to 0)
    after = 'after_example' # str | Cursor from the previous page's `next_cursor`. Reads the rows after it, in the same order, at the cost of one page however deep it is: use it instead of a large `offset`. Send the same filters with it. Not combined with `offset`; `total` is -1 on a cursor page. (optional)
    with_total = True # bool | Include the exact total row count. Set false on broad queries: the count scans every matching row, which on a season-wide filter costs far more than the page itself. `total` is then -1 and `has_next` still works. (optional) (default to True)
    season = [56] # List[int] | Seasons, as 8-digit numbers: 20232024 is 2023-24. (optional)
    sessions = ['sessions_example'] # List[str] | R for the regular season, P for the playoffs. Leave it out for both. (optional)

    try:
        # Game IDs with skater stats
        api_response = api_instance.read_stats_game_ids(limit=limit, offset=offset, after=after, with_total=with_total, season=season, sessions=sessions)
        print("The response of StatsApi->read_stats_game_ids:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StatsApi->read_stats_game_ids: %s\n" % e)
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

