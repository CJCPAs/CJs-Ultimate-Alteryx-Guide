# API Integration

[Home](../../README.md) > [Advanced Topics](./README.md) > API Integration

---

How to call a web API from Designer safely, and how to tell when a call has failed. For a worked example with paging and totals, see [API Data Extraction](../05-Use-Cases/04-API-Data-Extraction.md). *Written December 2026. Option labels vary by version, and the examples have not been run in Designer. The addresses are made up.*

---

## Before You Build

1. **Is there a connector or a database view?** Alteryx has connectors for many common systems. A supported connector is less work to maintain
2. **Do you have permission?** Check the provider's terms and your own data policy, including what you may send
3. **Read the API documentation** and write down: address, method, authentication, page size, rate limit, and what an error looks like
4. **Ask for a read-only key** if you only need to read

---

## The Basic Pattern

```
[Text Input: base URL]──[Formula: build URL]──[Download]──[Formula: status]──[Filter: success?]
                                                                               ├─T─[JSON Parse]──[shape]──[Output]
                                                                               └─F─[Error log]
```

### 1. Build the URL
```
[BaseURL] + "/orders?from=" + [FromDate] + "&to=" + [ToDate] + "&page=1&per_page=100"
```
Values with spaces or symbols (`&`, `#`, `+`) must be encoded. The Download tool has an option to encode the URL. If your URL is already encoded, such as a next-page link from the API, turn that option off, or it will be encoded twice.

### 2. Configure Download
| Tab | Setting |
|-----|---------|
| Basic | URL field; output to a field, as a string (UTF-8 for most JSON) |
| Headers | `Accept: application/json`, plus the authorization header |
| Payload | Method (GET, POST, and so on) and body |
| Connection | Timeout in seconds, 0 to 10,000. **0 means wait forever**, so set a limit |

The tool can also limit the number of records it sends per minute ([Download Tool](https://help.alteryx.com/20241/en/designer/tools/developer/download-tool.html)).

### 3. Check the status
**A failed call does not always raise an error.** The error page lands in `DownloadData` as if it were your data. Users have reported 401 and 429 replies passing straight through ([example](https://community.alteryx.com/t5/Alteryx-Designer-Desktop-Discussions/API-pagination-Headers/m-p/744494)).

`DownloadHeaders` starts with a line such as `HTTP/1.1 200 OK`. New Int32 field `StatusCode`:
```
ToNumber(Substring([DownloadHeaders], FindString([DownloadHeaders], " ") + 1, 3), 0, 1)
```
Filter: `[StatusCode] >= 200 AND [StatusCode] < 300`. Nulls go to the F output, which is what you want.

If your network adds a proxy or the API redirects, there may be more than one status line. Look at a real response before relying on the first.

| Status | Meaning | What to do |
|--------|---------|------------|
| 200-299 | Success | Continue, but still check that the content is what you expect |
| 400 | Bad request | Fix the URL or body. Retrying will not help |
| 401, 403 | Not signed in, or not allowed | Check the key and its permissions |
| 404 | Not found | Check the address |
| 429 | Too many requests | Slow down. Respect the `Retry-After` header |
| 500-599 | Problem on their side | Wait, then retry a few times |

Some APIs return 200 with an error message in the body. Check for that too.

---

## Authentication

| Type | How it is sent |
|------|----------------|
| API key | A header such as `X-API-Key: ...` |
| Bearer token | `Authorization: Bearer ...` |
| Basic | `Authorization: Basic ` + Base64 of `user:password`. Base64 is **not** encryption |
| OAuth client credentials | First a POST to get a short-lived token, then Bearer |

### Protect the key
- **A key typed into a Formula or Text Input tool is saved in the workflow file.** Anyone with the file has it. A key in the URL also ends up in server logs
- Use Data Connection Manager. The Download tool can use DCM credentials in headers and the body
- If a key was ever saved in a shared or committed file, treat it as exposed: revoke it and issue a new one. Deleting it from the file is not enough
- Do not write the request headers to a log or a Browse file

### OAuth client credentials
```
[Credentials]──[Download: POST token address]──[JSON Parse]──[access_token]──[Download: data request]
```
Tokens expire, often within an hour. In a long run, get a new one before it expires.

---

## Retries

Retry only what can succeed on a second try: 429, 500-599, and timeouts.

Use an [iterative macro](01-Macros.md#iterative-macros): failures go to the iteration output, with `Attempt` increased by 1; successes go to the normal output. Stop at a fixed number of attempts, and send what is left to an error output.

Wait longer each time. `POW(2, [Attempt])` seconds gives 2, 4, 8, and 16 for attempts 1 to 4, or 30 seconds in total. Designer has no simple "wait" setting for this, so people usually call a short pause in the [Python tool](04-Python-R-Integration.md) or [Run Command](../03-Tools-Reference/Developer/README.md#run-command).

**Be careful retrying a POST that creates something.** If the first request worked but the reply was lost, a retry creates a second payment or order. Use the API's idempotency key if it has one. If not, check whether the record exists first.

---

## Sending Data

Build the JSON body in a Formula tool:
```
'{"customer_id":' + ToString([CustomerID]) + ',"name":"' + [SafeName] + '"}'
```
Escape text first, backslashes before quotes:
```
[SafeName] = Replace(Replace([Name], "\", "\\"), '"', '\"')
```
A name like `Bob "Buzz" Lee` breaks the JSON without this. Line breaks and tabs need escaping too; the JSON Build tool can handle this for you.

Test against the provider's sandbox. Send one record, check it in their system, then send ten, then the rest.

---

## Alteryx Server Has an API Too

You can start a workflow on Alteryx Server from another system. Version 3 uses OAuth 2: get a token from `/webapi/oauth2/token` with the API key and secret in your Server profile, then POST to `/v3/workflows/{workflowId}/jobs`. An administrator must turn on API access. See [Workflow Endpoints](https://help.alteryx.com/current/en/server/api-overview/alteryx-server-api-v3/server-api-v3-objects/workflow-endpoints.html) and [Configuration and Authorization](https://help.alteryx.com/current/en/server/api-overview/alteryx-server-api-v3/server-api-configuration-and-authorization.html).

---

## Checklist

- [ ] No key or token in the workflow file
- [ ] Timeout is set and is not 0
- [ ] Every response's status is checked
- [ ] Failed calls are logged and visible to someone
- [ ] Rate limit respected
- [ ] All pages read, and the record count matches the API's own total
- [ ] Raw responses saved for a while, so you can re-parse without calling again

---

[← Building Macros](01-Macros.md) | [Next: Performance →](03-Performance.md)
