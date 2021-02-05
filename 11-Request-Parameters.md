Many methods in the [modules](https://github.com/henrikfroehling/Trakt.NET/wiki/10-Modules) accept [extended info](https://github.com/henrikfroehling/Trakt.NET/wiki/11-Request-Parameters#extended-info) specifications, [filters](https://github.com/henrikfroehling/Trakt.NET/wiki/11-Request-Parameters#filters) and / or collections with [multiple object ids](https://github.com/henrikfroehling/Trakt.NET/wiki/11-Request-Parameters#multiple-ids).

## Extended Info

A `TraktExtendedInfo` instance can be created to specify, how much data should be retrieved for a request. It is possible to create just one instance of it and use it for each request or to create a new instance of it for every new request.

To create an instance of `TraktExtendedInfo`, there are basically two ways.

```csharp
using TraktNet.Requests.Parameters;

var extendedInfo = new TraktExtendedInfo
{
    Full = true
};

// or

var extendedInfo = new TraktExtendedInfo().SetFull();
```

`TraktExtendedInfo` has several options you can set and also reset.

| Option | Set | Reset | Limitations |
|--------|-----|-------|-------------|
| Metadata | `SetMetadata()` or `Metadata = true` | `ResetMetadata()` or `Metadata = false` | Works only with `TraktClient.Sync.GetCollectionMoviesAsync()`, `TraktClient.Sync.GetCollectionShowsAsync()`, `TraktClient.Users.GetCollectionMoviesAsync()` and `TraktClient.Users.GetCollectionShowsAsync()`. Will be ignored otherwise. |
| Full | `SetFull()` or `Full = true` | `ResetFull()` or `Full = false` | None |
| NoSeasons | `SetNoSeasons()` or `NoSeasons = true` | `ResetNoSeasons()` or `NoSeasons = false` | Works only with `TraktClient.Sync.GetWatchedShowsAsync()` and `TraktClient.Users.GetWatchedShowsAsync()`. Will be ignored otherwise. |
| Episodes | `SetEpisodes()` or `Episodes = true` | `ResetEpisodes()` or `Episodes = false` | Works only with `TraktClient.Seasons.GetAllSeasonsAsync()`. Will be ignored otherwise. |
| GuestStars | `SetGuestStars()` or `GuestStars = true` | `ResetGuestStars()` or `GuestStars = false` | Works only with `TraktClient.Shows.GetShowPeopleAsync()`, `TraktClient.Seasons.GetSeasonPeopleAsync()` and `TraktClient.Episodes.GetEpisodePeopleAsync()`. Will be ignored otherwise. |

With `Reset[Option]()` you can disable a single option and with `Reset()` you can disable all options.

`TraktExtendedInfo` has a fluent interface which allows you to chain its method calls like in the following example.

```csharp
using TraktNet.Requests.Parameters;

var extendedInfo = new TraktExtendedInfo().SetMetadata().SetFull().SetNoSeasons().SetEpisodes().Reset().SetNoSeasons().Reset();
```

## Filters

There are four different filters you can use.

- `TraktCalendarFilter` for all methods in the `TraktClient.Calendars`
- `TraktMovieFilter` for some methods in the `TraktClient.Movies`
- `TraktShowFilter` for some methods in the `TraktClient.Shows`
- `TraktSearchModule` for the `GetTextQueryResultsAsync()` method in the `TraktClient.Search`

Each filter has a fluent interface which allows you to chain its method calls. For example, create a `TraktCalendarFilter` instance like this.

```csharp
using TraktNet.Requests.Parameters.Filter;

var filter = new TraktCalendarFilter().WithQuery("calendar movie")
                                      .WithYears(2016)
                                      .WithGenres("drama", "fantasy")
                                      .WithLanguages("en", "de")
                                      .WithCountries("us")
                                      .WithRuntimes(30, 60)
                                      .WithRatings(80, 95);
```

And edit it like this.

```csharp
filter.AddGenres("action", "science-fiction")
      .AddLanguages("fr");
```

All methods, which begin with `With...` will overwrite existing values. If you want to add values, you must use a method, which begins with `Add...`. With `Clear()` you can remove all current values in a filter.

## Multiple Ids