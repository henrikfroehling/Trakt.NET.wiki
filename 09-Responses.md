Trakt.NET has a response system with four different response types.

- `TraktNoContentResponse` for Trakt responses without content (HTTP Code 204)
- `TraktResponse<TContentType>` for Trakt responses that return only a single object, where `TContentType` is the type of that object
- `TraktListResponse<TContentType>` for Trakt responses that return a list of objects, where `TContentType` is the type of a list item object
- `TraktPagedResponse<TContentType>` for Trakt responses that return a list and pagination headers, where `TContentType` is the type of a list item object

## Response Properties

- `bool IsSuccess`, indicating whether a request was successful
- `Exception Exception`, containing the exception which was thrown on failure (only assigned, if `client.Configuration.ThrowResponseExceptions` is set to `false`

`TraktResponse<TContentType>`, `TraktListResponse<TContentType>` and `TraktPagedResponse<TContentType>` also have the following properties:

- `bool HasValue`, indicating whether a response contains a value (single object or list of objects)
- `TContentType Value`, the actual response value (single object for `TraktResponse` and `IEnumerable<TContentType>` for `TraktListResponse` and `TraktPagedResponse`)

## Exceptions

By default, the library throws an exception, when a request fails.
This means, you should wrap each request in a `try`-`catch`-block.

You can disable this behaviour with the following setting:

```csharp
client.Configuration.ThrowResponseExceptions = false;
```

If you disable exceptions, they are still thrown, but will be catched internally.

You should then check if a request succeded by wrapping it in an `if`-statement, since each response type is implicitly converted to `bool`:

```csharp
var response = await client.Shows.GetShowAsync("game-of-thrones");

if (response) // or if (response.IsSuccess && response.HasValue)
{
    // process response
    ITraktShow show = response.Value;
}
else
{
    // get the exception, if request failed
    Exception exception = response.Exception;
}
```

## Response Headers

Every response type (see above) contains response headers returned by the Trakt API.

Following headers are available in `TraktResponse<TContentType>` and `TraktListResponse<TContentType>`:

- `string SortBy`
- `string SortHow`
- `string AppliedSortBy`
- `string AppliedSortHow`
- `DateTime? StartDate`
- `DateTime? EndDate`
- `int? TrendingUserCount`
- `uint? Page`
- `uint? Limit`
- `bool? IsPrivateUser`
- `int? ItemId`
- `string ItemType`

Following headers are available in `TraktPagedResponse<TContentType>` additionally:

- `int? PageCount`
- `int? ItemCount`

`TraktNoContentResponse` doesn't contain any headers.
