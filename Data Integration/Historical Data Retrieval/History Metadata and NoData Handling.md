# History Metadata and NoData Handling

<cite>
**Referenced Files in This Document**   
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [TVHistoryMetadata Structure](#tvhistorymetadata-structure)
3. [Core Metadata Fields](#core-metadata-fields)
4. [Implementation Scenarios](#implementation-scenarios)
5. [Chart Behavior Impact](#chart-behavior-impact)
6. [Error vs. No-Data Distinction](#error-vs-no-data-distinction)
7. [Best Practices](#best-practices)

## Introduction

The TVHistoryMetadata class provides a standardized mechanism for communicating data completeness and gaps to the TradingView charting library. This metadata is essential for proper chart rendering, pagination, and user experience when dealing with incomplete or intermittent market data. The system enables data providers to accurately signal when data is legitimately absent versus when technical errors occur, allowing the charting library to respond appropriately in each scenario.

**Section sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L51-L65)

## TVHistoryMetadata Structure

The TVHistoryMetadata class serves as a container for metadata information passed to the onHistoryCallback during historical data retrieval operations. It provides the charting library with critical information about data availability beyond the raw bar data itself.

```mermaid
classDiagram
class TVHistoryMetadata {
+noData : Optional[bool]
+nextTime : Optional[int]
+__init__(noData : Optional[bool], nextTime : Optional[int])
}
```

**Diagram sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L51-L65)

**Section sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L51-L65)

## Core Metadata Fields

### noData Field

The `noData` field is a boolean flag that indicates the absence of additional data on the server. When set to `True`, it signals that no more historical data is available beyond the current request window. This is distinct from an empty result set due to a technical error.

```mermaid
flowchart TD
Start([Data Request]) --> CheckData["Check Data Availability"]
CheckData --> DataExists{"Data Exists?"}
DataExists --> |Yes| ReturnData["Return Bars with noData=False"]
DataExists --> |No| SetNoData["Set noData=True"]
SetNoData --> ReturnEmpty["Return Empty Bars with Metadata"]
ReturnEmpty --> End([Response Complete])
```

**Diagram sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L136)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L106)

**Section sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L57-L58)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L136)

### nextTime Field

The `nextTime` field contains a Unix timestamp (in milliseconds) indicating when the next available data point will be available. This enables efficient client-side pagination by allowing the charting library to make intelligent decisions about when to request additional data.

```mermaid
sequenceDiagram
participant Chart as "TradingView Chart"
participant Datafeed as "Data Provider"
Chart->>Datafeed : getBars(from=1609459200000, to=1609545600000)
Datafeed->>Datafeed : Query Data Store
Datafeed->>Chart : onResult(bars, metadata={nextTime : 1609632000000})
Chart->>Chart : Render Available Data
Chart->>Chart : Schedule Next Request at nextTime
Chart->>Datafeed : getBars(from=1609632000000, to=1609718400000)
```

**Diagram sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L58)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L101-L102)

**Section sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L58)

### info Field

The `info` field is not present in the current implementation of TVHistoryMetadata. The class currently only supports `noData` and `nextTime` fields for communicating data availability status.

**Section sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L51-L65)

## Implementation Scenarios

### Complete Datasets

For symbols with complete historical data, the `noData` flag should be set to `False` when returning data, and `nextTime` should be omitted or set to `None`. This indicates that the requested data range has been fully satisfied.

```mermaid
flowchart TD
CompleteStart([Complete Dataset Request]) --> QueryRange["Query Data for Range"]
QueryRange --> HasData{"Data Available?"}
HasData --> |Yes| ReturnComplete["Return Bars with noData=False"]
ReturnComplete --> CompleteEnd([Response Complete])
```

**Section sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L136)

### Partial History with Future Gaps

For symbols with intermittent availability (such as those affected by holidays or trading halts), the `noData` flag should be set to `True` when no data exists for the requested period, and `nextTime` should indicate when trading resumes.

```mermaid
flowchart TD
PartialStart([Partial History Request]) --> CheckHoliday["Check for Market Holidays"]
CheckHoliday --> IsHoliday{"Request Period is Holiday?"}
IsHoliday --> |Yes| SetNoDataWithNext["Set noData=True, nextTime=Next Trading Day"]
IsHoliday --> |No| ReturnAvailable["Return Available Bars with noData=False"]
SetNoDataWithNext --> ReturnHoliday["Return Empty with Metadata"]
ReturnHoliday --> PartialEnd([Response Complete])
ReturnAvailable --> PartialEnd
```

**Section sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L136)

### Symbols with Intermittent Availability

For delisted symbols or those with pre-market history only, `noData` should be set to `True` when requesting data beyond the symbol's active period, with `nextTime` omitted to indicate no future data will be available.

```mermaid
flowchart TD
IntermittentStart([Intermittent Symbol Request]) --> CheckActive["Check Symbol Active Status"]
CheckActive --> IsActive{"Symbol Still Active?"}
IsActive --> |No| CheckHistorical["Check Historical Range"]
IsActive --> |Yes| ReturnCurrent["Return Current Bars"]
CheckHistorical --> InRange{"Request in Historical Range?"}
InRange --> |Yes| ReturnHistorical["Return Historical Bars"]
InRange --> |No| SetFinalNoData["Set noData=True, nextTime=None"]
SetFinalNoData --> ReturnFinal["Return Empty with Final Metadata"]
ReturnHistorical --> IntermittentEnd([Response Complete])
ReturnCurrent --> IntermittentEnd
ReturnFinal --> IntermittentEnd
```

**Section sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L136)

## Chart Behavior Impact

The metadata provided through TVHistoryMetadata directly affects several aspects of chart behavior:

```mermaid
graph TD
Metadata[TVHistoryMetadata] --> GapRendering["Gap Rendering"]
Metadata --> ZoomBehavior["Zooming Behavior"]
Metadata --> LoadingIndicators["Loading Indicators"]
Metadata --> Pagination["Client-Side Pagination"]
GapRendering --> VisualGaps["Display Visual Gaps for noData=True Periods"]
ZoomBehavior --> PreventInfinite["Prevent Infinite Zoom into Empty Periods"]
LoadingIndicators --> ShowLoading["Show Loading State Until nextTime"]
Pagination --> SmartRequests["Make Smart Pagination Requests Based on nextTime"]
```

**Diagram sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L51-L65)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L101-L107)

**Section sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L51-L65)

## Error vs. No-Data Distinction

It is critical to distinguish between technical errors and legitimate absence of market data:

```mermaid
flowchart TD
Request[Data Request] --> Processing["Process Request"]
Processing --> Success{"Processing Successful?"}
Success --> |Yes| CheckData["Check Data Availability"]
Success --> |No| HandleError["Call onError with Error Message"]
CheckData --> DataExists{"Data Exists?"}
DataExists --> |Yes| ReturnWithData["Return Bars with noData=False"]
DataExists --> |No| ReturnNoData["Return Empty with noData=True"]
ReturnWithData --> Complete
ReturnNoData --> Complete
HandleError --> Complete
```

**Diagram sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L139-L141)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L106)

**Section sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L139-L141)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L106)

## Best Practices

1. **Always set noData appropriately**: Use `noData=True` for legitimate absence of market data (holidays, pre-market, delisted symbols) rather than returning empty results without metadata.

2. **Calculate nextTime accurately**: For intermittent data gaps, set `nextTime` to the exact timestamp when trading resumes to enable efficient client-side pagination.

3. **Avoid infinite loops**: When no more data will ever be available (e.g., delisted symbols), set `noData=True` without `nextTime` to signal the definitive end of data.

4. **Use onError for technical failures**: Reserve the `onError` callback for technical issues (network errors, database failures) rather than legitimate absence of market data.

5. **Maintain consistency**: Ensure metadata behavior is consistent across different symbol types and timeframes.

**Section sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L136-L141)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L106)