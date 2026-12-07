---
title: "Getting Started"
description: "Discover how to access and use the Padel API for professional padel data. Learn about authentication, coverage, rate limits, and supported tournaments."
---

> <Icon icon="sparkles" /> Prefer an AI assistant? Connect Claude or ChatGPT via [Padel Analyst](/padel-analyst).

## Authentication

The **Padel API** uses API tokens to authenticate requests. These are provided to you on your [API Tokens](https://padelapi.org/user/api-tokens) management page.

To authenticate, you need to include an `Authorization` header in all of your requests. In this header, you must state that you're using an API token (similar to [HTTP basic access authentication](https://en.wikipedia.org/wiki/Basic_access_authentication)).

For example:

```bash
curl -i -X GET \
  'https://padelapi.org/api/seasons' \
  -H 'Authorization: Bearer YOUR_API_TOKEN_HERE'
```

Either if the API key isn't valid, or you don't provide an `Authorization` header at all, you'll receive a `401` status code as response

## Tournaments Coverage

To guarantee the highest data quality and consistency, Padel API currently focuses on the following tournament levels.

This ensures comprehensive and timely coverage of draws, schedules, matches, results, and statistics.

Feature availability varies by tournament level. Refer to the tables below for the current availability of Score, Qualy, Live, and Stats coverage. For guidance on keeping your local data up to date, see the [Data Synchronization](/guides/data-synchronization) guide.

### Padel FIP & Premier Padel

Lower-tier events (such as FIP Rise, FIP Promises, and national or exhibition events) may have incomplete or inconsistent data at the source, so we cannot guarantee the same quality.

![Padel API](https://raw.githubusercontent.com/ferranfg/docs.padelapi.org/refs/heads/master/images/padelapi-padelfip-2.jpeg)

| Level           | Score | Qualy | Live  | Stats |
|-----------------|-------|-------|-------|-------|
| `major`         |✅     |✅     |✅     |✅     |
| `p1`            |✅     |✅     |✅     |✅     |
| `p2`            |✅     |✅     |✅     |✅     |
| `finals`        |✅     |—      |✅     |✅     |
| `fip_platinum`  |✅     |✅     |✅     |✅     |
| `fip_gold`      |✅     |❌     |❌     |❌     |
| `fip_silver`    |✅     |❌     |❌     |❌     |
| `fip_bronze`    |✅     |❌     |❌     |❌     |
| `fip_finals`    |✅     |—      |✅     |✅     |
| `fip_other`*    |✅     |❓     |❓     |❓     |

*Other tournaments may include manually curated individual FIP events of particular relevance, such as the FIP World Cup Pairs and the FIP World Cup. Availability of Qualy, Live and Stats depends on each event.

### World Padel Tour

The World Padel Tour (WPT) was the leading professional circuit until 2023. We provide scores for its main event categories. Qualy, Live and Stats data are not available at this level.

| Level           | Score | Qualy | Live  | Stats |
|-----------------|-------|-------|-------|-------|
| `wpt_master`    |✅     |❌     |—      |❌     |
| `wpt_1000`      |✅     |❌     |—      |❌     |
| `wpt_500`       |✅     |❌     |—      |❌     |
| `wpt_final`     |✅     |❌     |—      |❌     |

### Padel Pro Tour

The Padel Pro Tour (PPT) was the main professional circuit in Spain and the predecessor of the World Padel Tour. We provide scores for its full range of event categories. Qualy, Live and Stats data are not available at this level.

| Level               | Score | Qualy | Live  | Stats |
|---------------------|-------|-------|-------|-------|
| `ppt_master`        |✅     |❌     |—      |❌     |
| `ppt_international` |✅     |❌     |—      |❌     |
| `ppt_promotional`   |✅     |❌     |—      |❌     |
| `ppt_final`         |✅     |❌     |—      |❌     |
| `ppt_other`         |✅     |❌     |—      |❌     |

### Historical Coverage

Our historical depth varies by season, and we are continuously expanding it as more data meets our quality standards.

<Note>
  **From 2023 onwards**, we provide **complete draws** for the covered tournament levels — every round, from the opening round through to the final.

  **From 2006 to 2022**, we currently provide **finals only**. We are actively reconstructing the earlier rounds of these events and will add them as they become available.
</Note>


## Rate Limits

The **Padel API** limits the number of requests you can make to protect the service and ensure fair usage for all users.

| Limit               | Free       | Plus & Pro    | Business    |
|----------------------|------------|---------------|-------------|
| Requests per minute  | 10         | 60            | 500         |
| Requests per day     | 2,000      | 4,000         | 100,000     |
| Requests per month   | 50,000     | 50,000        | 2,000,000   |

When you exceed a rate limit, the API returns a [`429 Too Many Requests`](/error-codes#429-too-many-requests) error. Wait until the limit resets before making additional requests.

The API includes the following headers in responses to help you track your usage. They describe whichever limit, per minute or per day, is closest to running out:

| Header                  | Description                                                              |
|-------------------------|--------------------------------------------------------------------------|
| `X-RateLimit-Limit`     | Maximum number of requests allowed in the window                         |
| `X-RateLimit-Remaining` | Number of requests remaining in the current window                       |
| `Retry-After`           | Only on `429` responses. Seconds until the exceeded limit resets         |
| `X-RateLimit-Reset`     | Only on `429` responses. Unix timestamp at which the exceeded limit resets |

<Tip>
  Use caching strategies and monitor `X-RateLimit-Remaining` to avoid hitting the limit. After a `429`, stop sending requests until `Retry-After` has passed: error responses are not worth caching, and retrying them in a loop keeps the limit exhausted.
</Tip>

You can track your API usage at any time from the [Logs & Quota](https://padelapi.org/explore/resources/logs) page. It shows a detailed breakdown of your recent requests, along with your daily and monthly quota consumption, so you always know how much of your plan you've used and how much remains.

## Pagination

Several endpoints return paginated results.

By default, the **Padel API** only returns the first 15 results for those endpoints. You can use optional query parameters to increase or decrease the number of results.

| Parameter  | Description                                                         |
|------------|---------------------------------------------------------------------|
| `per_page` | Number of results to return per page (default: 15, min: 1, max: 50). Larger values return 50 |
| `page`     | Page number to retrieve, starting at 1                              |

## Dates and Time Zones

Date filters use the same names on every endpoint that accepts them:

| Parameter                         | Description |
|-----------------------------------|-------------|
| `after_date`, `before_date`       | Day range in `YYYY-MM-DD`, both ends included. On matches they apply to the day played; on tournaments, to the days the event runs, so a tournament in progress matches both |
| `updated_after`, `updated_before` | Datetime range in ISO 8601 on the last update of the record, for incremental syncs |

Dates without a time, such as `played_at`, are the local day of the tournament. Timestamps are ISO 8601 with their offset, and fields that have a tournament-local version carry it with a `_local` suffix.

## Filtering

Filters share their names and values across endpoints:

| Parameter              | Description |
|------------------------|-------------|
| `level`                | One or more level codes from the [coverage tables](#tournaments-coverage), comma-separated (`major,p1`) or repeated (`level[]=major&level[]=p1`) |
| `category`             | `men` or `women` |
| `draw`                 | Match listings return the main draw unless you set `draw` (`qualy`, `group`, `placement` or `all`) |
| `sort_by`, `order_by`  | Field to sort by, from the values listed on each endpoint, and direction, `asc` or `desc` |

Query parameters that an endpoint does not accept are ignored rather than rejected, so a misspelled filter returns unfiltered results. Check the endpoint's reference page for the exact parameter names.

## Status Codes

The **Padel API** uses conventional HTTP response codes to indicate whether a request was successful (`2XX` codes) or resulted in an error (`4XX` and `5XX` codes).

See the [Padel API Response Codes](/error-codes) page for what each code means and how to handle it.

## Roadmap & Issues

❇️ View the official [Padel API public roadmap](https://github.com/users/ferranfg/projects/2).

Our product roadmap is where you can learn about what features we're working on, what stage they're in, and when we expect to bring them to you. Have any questions or comments about items on the roadmap? Share your feedback via [Padel API public issues](https://github.com/ferranfg/docs.padelapi.org/issues).
