# Historical Data Retrieval

<cite>
**Referenced Files in This Document**   
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py)
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py)
- [TVSymbolInfo.py](file://pytradingview/datafeed/TVSymbolInfo.py)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py)
- [TVCallbacks.py](file://pytradingview/datafeed/TVCallbacks.py)
- [TVTypes.py](file://pytradingview/datafeed/TVTypes.py)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Parameters of getBars Method](#core-parameters-of-getbars-method)
3. [TVBar Object Construction](#tvbar-object-construction)
4. [Time Alignment by Resolution](#time-alignment-by-resolution)
5. [TVHistoryMetadata and Data Completeness](#tvhistorymetadata-and-data-completeness)
6. [Implementation Examples for Data Sources](#implementation-examples-for-data-sources)
7. [Pagination, Rate Limiting, and Caching](#pagination-rate-limiting-and-caching)
8. [Best Practices for Timezone and Session Handling](#best-practices-for-timezone-and-session-handling)
9. [Common Issues and Error Handling](#common-issues-and-error-handling)
10. [Conclusion](#conclusion)

## Introduction
This document provides a comprehensive guide to implementing historical data retrieval using the `getBars` method in the TVDatafeed system. It covers the required parameters, proper construction of data objects, time alignment rules, metadata signaling, and best practices for integration with various data sources. The implementation is based on the TradingView datafeed API specification and demonstrates how to properly serve OHLCV (Open, High, Low, Close, Volume) bar data to charting clients.

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L95-L106)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py#L36-L38)

## Core Parameters of getBars Method
The `getBars` method is the primary interface for retrieving historical market data. It accepts five key parameters that define the data request:

- **symbolInfo**: An instance of `TVLibrarySymbolInfo` containing complete metadata about the financial instrument, including name, exchange, timezone, trading sessions, and formatting rules.
- **resolution**: A `ResolutionString` indicating the time interval for bars (e.g., "1", "5", "15", "60", "1D", "1W", "1M").
- **periodParams**: A `TVPeriodParams` object specifying the time range and pagination details for the request.
- **onResult**: A callback function of type `TVHistoryCallback` that receives the retrieved bars and metadata.
- **onError**: A callback function of type `TVDatafeedErrorCallback` that handles any errors during data retrieval.

The `TVPeriodParams` object contains four attributes: `from_` (start timestamp), `to` (end timestamp), `countBack` (number of bars to retrieve), and `firstDataRequest` (flag indicating initial load). When supported, `countBack` takes precedence over the time range for precise bar count control.

```mermaid
classDiagram
class TVPeriodParams {
+int from_
+int to
+int countBack
+bool firstDataRequest
}
class TVLibrarySymbolInfo {
+str name
+str description
+str type
+str session
+str exchange
+str listed_exchange
+Timezone timezone
+SeriesFormat format
+int pricescale
+int minmov
}
class TVDatafeed {
+getBars(symbolInfo, resolution, periodParams, onResult, onError) void
}
TVDatafeed --> TVPeriodParams : "uses"
TVDatafeed --> TVLibrarySymbolInfo : "uses"
```

**Diagram sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L164-L184)
- [TVSymbolInfo.py](file://pytradingview/datafeed/TVSymbolInfo.py#L58-L167)

**Section sources**
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py#L36-L38)
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L164-L184)
- [TVSymbolInfo.py](file://pytradingview/datafeed/TVSymbolInfo.py#L58-L167)

## TVBar Object Construction
The `TVBar` class represents a single OHLCV data point with properly formatted timestamps. Each bar must be constructed with the following attributes:

- **time**: Unix timestamp in milliseconds, always in UTC timezone
- **open**: Opening price for the period
- **high**: Highest price during the period
- **low**: Lowest price during the period
- **close**: Closing price for the period
- **volume**: Trading volume (optional)

The timestamp must be aligned according to the resolution. For intraday bars, the time should represent the start of the period. For daily, weekly, and monthly bars, the time should be set to 00:00 UTC of the trading day (not session start day). The `to_dict()` method converts the bar to a dictionary format suitable for transmission.

```mermaid
classDiagram
class TVBar {
+int time
+float open
+float high
+float low
+float close
+Optional[float] volume
+to_dict() dict
}
TVBar : "time in UTC milliseconds"
TVBar : "daily/weekly/monthly at 00 : 00 UTC"
```

**Diagram sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L9-L48)

**Section sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L9-L48)

## Time Alignment by Resolution
Proper time alignment is critical for correct chart display. The alignment rules vary by resolution:

- **Intraday resolutions** ("1", "5", "15", etc.): Timestamps must be aligned to the exact minute boundary corresponding to the resolution (e.g., 5-minute bars at :00, :05, :10, etc.)
- **Daily resolution** ("1D"): Timestamps must be at 00:00 UTC of the trading day
- **Weekly resolution** ("1W"): Timestamps must be at 00:00 UTC on the first day of the trading week (typically Monday)
- **Monthly resolution** ("1M"): Timestamps must be at 00:00 UTC on the first day of the trading month

The alignment ensures that bars are properly positioned on the chart regardless of the viewer's local timezone. The TradingView library handles timezone conversion for display based on the symbol's timezone metadata.

```mermaid
flowchart TD
Start([Resolution Type]) --> Intraday{"Intraday?"}
Intraday --> |Yes| AlignMinutes["Align to minute boundary<br/>e.g., 5-min: 00,05,10,15..."]
Intraday --> |No| Daily{"Daily?"}
Daily --> |Yes| AlignDaily["Set to 00:00 UTC<br/>of trading day"]
Daily --> |No| Weekly{"Weekly?"}
Weekly --> |Yes| AlignWeekly["Set to 00:00 UTC<br/>of first trading day"]
Weekly --> |No| Monthly{"Monthly?"}
Monthly --> |Yes| AlignMonthly["Set to 00:00 UTC<br/>of first trading day"]
Monthly --> |No| Invalid["Invalid resolution"]
AlignMinutes --> End([Aligned Timestamp])
AlignDaily --> End
AlignWeekly --> End
AlignMonthly --> End
Invalid --> End
```

**Section sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L15-L17)

## TVHistoryMetadata and Data Completeness
The `TVHistoryMetadata` class provides additional information about the data series to the charting library. It has two optional attributes:

- **noData**: Boolean flag indicating whether no more historical data is available beyond the current range
- **nextTime**: Unix timestamp (in milliseconds) of the next available bar in history

When `noData` is set to `True`, the charting library will stop requesting older data, preventing unnecessary server calls. This is particularly important for instruments with finite historical data. The `nextTime` field enables efficient pagination by informing the client when the next bar becomes available, which is useful for real-time data streaming and backfilling.

```mermaid
classDiagram
class TVHistoryMetadata {
+Optional[bool] noData
+Optional[int] nextTime
}
TVHistoryMetadata : "Signals data completeness"
TVHistoryMetadata : "Enables efficient pagination"
```

**Diagram sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L51-L65)

**Section sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L51-L65)

## Implementation Examples for Data Sources
The `BADatafeed` class provides a concrete implementation example that can be adapted for various data sources:

### REST API Integration
For REST API data sources, implement asynchronous HTTP requests within the `getBars` method. Use connection pooling and proper timeout handling. Cache responses when appropriate to reduce API calls and handle rate limiting.

### Database Retrieval
For database-backed implementations, construct efficient queries using the `from_`, `to`, and `countBack` parameters. Use indexed timestamp columns and consider partitioning strategies for large datasets. Implement connection pooling and query optimization.

### File Storage
For file-based storage (CSV, Parquet, etc.), implement efficient file reading with memory mapping when possible. Use appropriate file indexing or pre-processing to enable fast time-range queries.

The base implementation in `TVDatafeed` provides a template that should be extended with actual data retrieval logic, while maintaining the proper callback structure and error handling.

```mermaid
sequenceDiagram
participant Client
participant TVDatafeed
participant DataSource
Client->>TVDatafeed : getBars(request)
TVDatafeed->>DataSource : Retrieve data
alt Data Available
DataSource-->>TVDatafeed : Return bars
TVDatafeed->>TVDatafeed : Construct TVBar objects
TVDatafeed->>Client : onResult(bars, metadata)
else Error
DataSource-->>TVDatafeed : Error
TVDatafeed->>Client : onError(message)
end
```

**Diagram sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L110-L140)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L95-L106)

**Section sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L110-L140)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L95-L106)

## Pagination, Rate Limiting, and Caching
Effective data retrieval requires careful consideration of pagination, rate limiting, and caching strategies:

- **Pagination**: Use the `countBack` parameter when supported to retrieve exact bar counts. For time-range based pagination, use the `nextTime` field in `TVHistoryMetadata` to inform the client of available data.
- **Rate Limiting**: Implement client-side throttling and server-side rate limiting awareness. Use exponential backoff for retry logic when rate limits are exceeded.
- **Caching**: Implement multi-level caching with in-memory caches for frequently accessed data and persistent caches for historical data. Use appropriate cache invalidation strategies based on data freshness requirements.

The datafeed should track request patterns and optimize accordingly, potentially pre-fetching data that is likely to be requested next based on user navigation patterns.

**Section sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L110-L140)

## Best Practices for Timezone and Session Handling
Proper timezone and trading session handling is essential for accurate data representation:

- Always store and transmit timestamps in UTC milliseconds
- Use the `timezone` field in `TVLibrarySymbolInfo` to determine the exchange's local timezone
- Align daily bars to 00:00 UTC of the trading day, not the session start time
- Handle trading session boundaries correctly, especially for instruments with extended or pre-market sessions
- Consider corporate actions and their impact on historical data alignment

The `subsessions` field in `TVLibrarySymbolInfo` can be used to define extended trading periods, allowing the charting library to properly display session breaks and after-hours trading.

**Section sources**
- [TVSymbolInfo.py](file://pytradingview/datafeed/TVSymbolInfo.py#L58-L167)
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L9-L17)

## Common Issues and Error Handling
Several common issues can occur during historical data retrieval:

- **Timestamp misalignment**: Bars not properly aligned to resolution boundaries, causing display artifacts
- **Incomplete data sets**: Gaps in historical data due to holidays, exchange closures, or data source limitations
- **Timezone conversion errors**: Incorrect conversion between UTC and exchange timezones
- **Resolution support mismatches**: Requesting unsupported resolutions

These issues should be handled through proper validation and the `onError` callback. The error callback should provide clear, actionable error messages to facilitate debugging. For data gaps, use the `noData` flag in `TVHistoryMetadata` to indicate the end of available history.

```mermaid
flowchart TD
Request[getBars Request] --> Validate[Validate Parameters]
Validate --> |Invalid| ErrorPath[Call onError]
Validate --> |Valid| Retrieve[Retrieve Data]
Retrieve --> |Success| Format[Format TVBar Objects]
Retrieve --> |Failure| ErrorPath
Format --> CheckGaps[Check for Data Gaps]
CheckGaps --> |Gaps Present| SetNoData[Set noData=True]
CheckGaps --> |Complete| NoNoData[Set noData=False]
SetNoData --> Return[Call onResult]
NoNoData --> Return
ErrorPath --> Return
Return --> Client[Client Receives Data or Error]
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L95-L106)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L110-L140)

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L95-L106)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L110-L140)

## Conclusion
Implementing historical data retrieval through the `getBars` method requires careful attention to parameter handling, time alignment, data formatting, and error management. By following the patterns demonstrated in the `TVDatafeed` and `BADatafeed` classes, developers can create robust datafeed implementations that integrate seamlessly with TradingView's charting library. Key considerations include proper UTC timestamp formatting, resolution-specific time alignment, effective use of `TVHistoryMetadata` for data completeness signaling, and appropriate error handling through the callback system. These practices ensure reliable and efficient historical data delivery for financial charting applications.