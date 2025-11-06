# Historical Data Retrieval

<cite>
**Referenced Files in This Document**   
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py)
- [TVSymbolInfo.py](file://pytradingview/datafeed/TVSymbolInfo.py)
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py)
- [TVTypes.py](file://pytradingview/datafeed/TVTypes.py)
- [TVCallbacks.py](file://pytradingview/datafeed/TVCallbacks.py)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py)
- [TVBridge.py](file://pytradingview/core/TVBridge.py)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Components](#core-components)
3. [Architecture Overview](#architecture-overview)
4. [Detailed Component Analysis](#detailed-component-analysis)
5. [Dependency Analysis](#dependency-analysis)
6. [Performance Considerations](#performance-considerations)
7. [Troubleshooting Guide](#troubleshooting-guide)
8. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive guidance on implementing historical data retrieval in custom datafeeds for the PyTradingView framework. It focuses on the core methods required for integrating with TradingView's charting library, specifically the `resolve_symbol` and `getBars` methods of the TVDatafeed class. The documentation covers the complete workflow from symbol resolution to historical data fetching, including proper formatting of symbol information, OHLCV data structure, and integration with the TVBridge for seamless chart synchronization. The implementation follows TradingView's datafeed API specification and demonstrates best practices for handling real-world scenarios such as pagination, error handling, and performance optimization.

## Core Components
The historical data retrieval system in PyTradingView is built around several core components that work together to provide market data to TradingView charts. The TVDatafeed class serves as the foundation, implementing the necessary interfaces for symbol resolution and historical data retrieval. The TVSymbolInfo class contains comprehensive metadata about trading instruments, while the TVBar class defines the structure for OHLCV (Open, High, Low, Close, Volume) data points. The BADatafeed class provides a concrete implementation example, demonstrating how to inherit from TVDatafeed and implement the required methods for a cryptocurrency datafeed. The TVBridge component facilitates communication between the Python backend and the TradingView frontend, ensuring proper data synchronization.

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L45-L161)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L25-L172)
- [TVSymbolInfo.py](file://pytradingview/datafeed/TVSymbolInfo.py#L58-L167)
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L9-L48)

## Architecture Overview

```mermaid
graph TD
subgraph "Frontend"
TVChart[TradingView Chart]
TVWidget[TVWidget]
end
subgraph "Bridge"
TVBridge[TVBridge]
end
subgraph "Backend"
TVDatafeed[TVDatafeed]
BADatafeed[BADatafeed]
DataAPI[External Data API]
end
TVChart --> TVWidget --> TVBridge
TVBridge --> TVDatafeed
TVDatafeed --> BADatafeed
BADatafeed --> DataAPI
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L45-L161)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L25-L172)
- [TVBridge.py](file://pytradingview/core/TVBridge.py#L26-L323)

## Detailed Component Analysis

### TVDatafeed Class Analysis
The TVDatafeed class is the central component for implementing custom datafeeds in the PyTradingView framework. It combines multiple interfaces to provide a complete implementation of the TradingView datafeed API. The class inherits from TVIExternalDatafeed, TVIDatafeedChartApi, and TVIDatafeedQuotesApi, implementing methods for configuration, symbol search, symbol resolution, historical data retrieval, and real-time updates. The base implementation provides default behavior and logging, but requires subclasses to override key methods to provide actual data.

#### For Object-Oriented Components:
```mermaid
classDiagram
class TVIExternalDatafeed {
<<interface>>
+onReady(callback : TVOnReadyCallback) void
}
class TVIDatafeedChartApi {
<<interface>>
+searchSymbols(userInput : str, exchange : str, symbolType : str, onResult : TVSearchSymbolsCallback) void
+resolveSymbol(symbolName : str, onResolve : TVResolveCallback, onError : TVDatafeedErrorCallback, extension : Optional[TVSymbolResolveExtension]) void
+getBars(symbolInfo : TVLibrarySymbolInfo, resolution : ResolutionString, periodParams : TVPeriodParams, onResult : TVHistoryCallback, onError : TVDatafeedErrorCallback) void
+subscribeBars(symbolInfo : TVLibrarySymbolInfo, resolution : ResolutionString, onTick : TVSubscribeBarsCallback, listenerGuid : str, onResetCacheNeededCallback : Callable[[], None]) void
+unsubscribeBars(listenerGuid : str) void
}
class TVIDatafeedQuotesApi {
<<interface>>
+getQuotes(symbols : List[str], onDataCallback : TVQuotesCallback, onErrorCallback : TVQuotesErrorCallback) void
+subscribeQuotes(symbols : List[str], fastSymbols : List[str], onRealtimeCallback : TVQuotesCallback, listenerGUID : str) void
+unsubscribeQuotes(listenerGUID : str) void
}
class TVDatafeed {
-_configuration : Optional[TVDatafeedConfiguration]
-_subscribers : Dict[str, Any]
-_quote_subscribers : Dict[str, Any]
+__init__() void
+onReady(callback : TVOnReadyCallback) void
+searchSymbols(userInput : str, exchange : str, symbolType : str, onResult : TVSearchSymbolsCallback) void
+resolveSymbol(symbolName : str, onResolve : TVResolveCallback, onError : TVDatafeedErrorCallback, extension : Optional[TVSymbolResolveExtension]) void
+getBars(symbolInfo : TVLibrarySymbolInfo, resolution : ResolutionString, periodParams : TVPeriodParams, onResult : TVHistoryCallback, onError : TVDatafeedErrorCallback) void
+subscribeBars(symbolInfo : TVLibrarySymbolInfo, resolution : ResolutionString, onTick : TVSubscribeBarsCallback, listenerGuid : str, onResetCacheNeededCallback : Callable[[], None]) void
+unsubscribeBars(listenerGuid : str) void
+getQuotes(symbols : List[str], onDataCallback : TVQuotesCallback, onErrorCallback : TVQuotesErrorCallback) void
+subscribeQuotes(symbols : List[str], fastSymbols : List[str], onRealtimeCallback : TVQuotesCallback, listenerGUID : str) void
+unsubscribeQuotes(listenerGUID : str) void
}
TVIExternalDatafeed <|-- TVDatafeed
TVIDatafeedChartApi <|-- TVDatafeed
TVIDatafeedQuotesApi <|-- TVDatafeed
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L45-L161)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py#L13-L91)

### resolve_symbol Method Analysis
The `resolve_symbol` method is responsible for providing comprehensive metadata about a trading instrument when a user selects it in the TradingView interface. This method takes a symbol name and returns a TVLibrarySymbolInfo object containing all necessary information for chart rendering and data retrieval. The implementation must handle both successful resolution and error cases, calling the appropriate callback functions. The TVLibrarySymbolInfo class contains numerous attributes that define the symbol's characteristics, including exchange information, trading sessions, price formatting, and supported resolutions.

#### For Object-Oriented Components:
```mermaid
classDiagram
class TVLibrarySymbolInfo {
+name : str
+description : str
+type : str
+session : str
+exchange : str
+listed_exchange : str
+timezone : Timezone
+format : SeriesFormat
+pricescale : int
+minmov : int
+ticker : Optional[str]
+base_name : Optional[str]
+long_description : Optional[str]
+session_display : Optional[str]
+session_holidays : Optional[str]
+corrections : Optional[str]
+fractional : bool
+minmove2 : int
+variable_tick_size : Optional[bool]
+has_intraday : bool
+supported_resolutions : Optional[List[ResolutionString]]
+intraday_multipliers : List[str]
+has_seconds : bool
+has_ticks : bool
+seconds_multipliers : Optional[List[str]]
+build_seconds_from_ticks : bool
+has_daily : bool
+daily_multipliers : List[str]
+has_weekly_and_monthly : bool
+weekly_multipliers : List[str]
+monthly_multipliers : List[str]
+has_empty_bars : bool
+visible_plots_set : VisiblePlotsSet
+volume_precision : int
+data_status : Optional[DataStatus]
+delay : Optional[int]
+expired : bool
+expiration_date : Optional[int]
+sector : Optional[str]
+industry : Optional[str]
+currency_code : Optional[str]
+original_currency_code : Optional[str]
+unit_id : Optional[str]
+original_unit_id : Optional[str]
+unit_conversion_types : Optional[Dict[str, str]]
+subsession_id : Optional[SessionId]
+subsessions : Optional[List[TVLibrarySubsessionInfo]]
+price_source_id : Optional[str]
+price_sources : Optional[List[TVSymbolInfoPriceSource]]
+logo_urls : Optional[List[str]]
+exchange_logo : Optional[str]
+library_custom_fields : Optional[Dict[str, Any]]
}
class TVSymbolResolveExtension {
+currencyCode : Optional[str]
+unitId : Optional[str]
+session : Optional[str]
}
class TVResolveCallback {
<<interface>>
+__call__(symbolInfo : TVLibrarySymbolInfo) void
}
class TVDatafeedErrorCallback {
<<interface>>
+__call__(error : str) void
}
TVDatafeed --> TVLibrarySymbolInfo : "returns"
TVDatafeed --> TVSymbolResolveExtension : "uses"
TVDatafeed --> TVResolveCallback : "calls on success"
TVDatafeed --> TVDatafeedErrorCallback : "calls on error"
```

**Diagram sources**
- [TVSymbolInfo.py](file://pytradingview/datafeed/TVSymbolInfo.py#L58-L167)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L84-L93)
- [TVCallbacks.py](file://pytradingview/datafeed/TVCallbacks.py#L29-L29)

### getBars Method Analysis
The `getBars` method handles the retrieval of historical OHLCV data for charting purposes. It receives a symbol information object, resolution string, and period parameters, then returns a list of TVBar objects containing the historical data. The method must properly handle pagination through the TVPeriodParams object, which includes from/to timestamps and countBack parameter. The response includes both the data bars and metadata indicating whether more data is available. This method is critical for chart initialization and scrolling, requiring efficient data retrieval and proper error handling.

#### For Object-Oriented Components:
```mermaid
classDiagram
class TVBar {
+time : int
+open : float
+high : float
+low : float
+close : float
+volume : Optional[float]
+to_dict() dict
}
class TVPeriodParams {
+from_ : int
+to : int
+countBack : int
+firstDataRequest : bool
}
class TVHistoryMetadata {
+noData : Optional[bool]
+nextTime : Optional[int]
}
class TVHistoryCallback {
<<interface>>
+__call__(bars : List[TVBar], metadata : Optional[TVHistoryMetadata]) void
}
class TVDatafeedErrorCallback {
<<interface>>
+__call__(error : str) void
}
TVDatafeed --> TVBar : "returns in list"
TVDatafeed --> TVPeriodParams : "receives"
TVDatafeed --> TVHistoryMetadata : "returns with data"
TVDatafeed --> TVHistoryCallback : "calls with result"
TVDatafeed --> TVDatafeedErrorCallback : "calls on error"
```

**Diagram sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L9-L65)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L95-L105)
- [TVCallbacks.py](file://pytradingview/datafeed/TVCallbacks.py#L35-L35)

### BADatafeed Implementation Example
The BADatafeed class provides a concrete implementation of the TVDatafeed interface, specifically designed for cryptocurrency data from exchanges like Binance. It demonstrates how to properly configure the datafeed with supported exchanges and resolutions, implement symbol search functionality, and resolve symbols with appropriate metadata. The implementation includes error handling and logging to facilitate debugging. This example serves as a template for creating custom datafeeds for other data sources.

#### For Object-Oriented Components:
```mermaid
classDiagram
class BADatafeed {
-_configuration : TVDatafeedConfiguration
+__init__() void
+onReady(callback : TVOnReadyCallback) void
+searchSymbols(userInput : str, exchange : str, symbolType : str, onResult : TVSearchSymbolsCallback) void
+resolveSymbol(symbolName : str, onResolve : TVResolveCallback, onError : TVDatafeedErrorCallback, extension : Optional[TVSymbolResolveExtension]) void
+getBars(symbolInfo : TVLibrarySymbolInfo, resolution : ResolutionString, periodParams : TVPeriodParams, onResult : TVHistoryCallback, onError : TVDatafeedErrorCallback) void
+subscribeBars(symbolInfo : TVLibrarySymbolInfo, resolution : ResolutionString, onTick : TVSubscribeBarsCallback, listenerGuid : str, onResetCacheNeededCallback : Callable[[], None]) void
}
class TVDatafeedConfiguration {
+exchanges : List[TVExchange]
+supported_resolutions : List[ResolutionString]
+supports_marks : bool
+supports_time : bool
+supports_timescale_marks : bool
}
class TVExchange {
+value : str
+name : str
+desc : str
}
TVDatafeed <|-- BADatafeed
BADatafeed --> TVDatafeedConfiguration : "configures"
TVDatafeedConfiguration --> TVExchange : "contains"
```

**Diagram sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L25-L172)
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L134-L161)

## Dependency Analysis

```mermaid
graph TD
TVDatafeed --> TVInterfaces
TVDatafeed --> TVCallbacks
TVDatafeed --> TVDataStructures
TVDatafeed --> TVSymbolInfo
TVDatafeed --> TVTypes
BADatafeed --> TVDatafeed
BADatafeed --> TVDataStructures
BADatafeed --> TVSymbolInfo
TVBridge --> TVDatafeed
TVBridge --> TVBridgeObject
TVDataStructures --> TVTypes
TVSymbolInfo --> TVTypes
TVCallbacks --> TVDataStructures
TVCallbacks --> TVSymbolInfo
TVCallbacks --> TVBridgeObject
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L45-L161)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L25-L172)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py#L13-L91)
- [TVCallbacks.py](file://pytradingview/datafeed/TVCallbacks.py#L25-L67)
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L9-L233)
- [TVSymbolInfo.py](file://pytradingview/datafeed/TVSymbolInfo.py#L6-L235)
- [TVTypes.py](file://pytradingview/datafeed/TVTypes.py#L6-L52)
- [TVBridge.py](file://pytradingview/core/TVBridge.py#L26-L323)

## Performance Considerations
When implementing historical data retrieval, several performance considerations should be addressed. Caching responses can significantly reduce API calls and improve response times, especially for frequently accessed symbols and timeframes. Pre-fetching common timeframes (such as 1D, 1W) during initialization can provide a smoother user experience when switching between chart views. For large datasets, implementing proper pagination using the countBack parameter in TVPeriodParams helps manage memory usage and network bandwidth. When integrating with external APIs like Binance or Alpha Vantage, handling rate limiting through exponential backoff and request queuing prevents service disruptions. Network timeouts should be configured appropriately to balance responsiveness with reliability, typically between 5-10 seconds for REST API calls. For real-time data, maintaining WebSocket connections rather than polling reduces both server load and network traffic.

## Troubleshooting Guide
Common issues in historical data retrieval implementation include invalid symbol errors, rate limiting from external APIs, and network timeouts. For invalid symbols, ensure the resolve_symbol method properly validates symbol names against the available instruments and returns appropriate error messages. When encountering rate limiting, implement retry logic with exponential backoff and consider caching responses to reduce API calls. Network timeouts can be addressed by implementing proper timeout handling and fallback mechanisms. Debugging should leverage the logging framework to trace method calls and responses. The BADatafeed example provides a solid foundation for troubleshooting, with comprehensive logging in each method. When integrating with the TVBridge, ensure the bridge is properly initialized and the connection between Python and JavaScript components is established before attempting data retrieval.

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L84-L93)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L95-L105)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L25-L172)
- [TVBridge.py](file://pytradingview/core/TVBridge.py#L26-L323)

## Conclusion
Implementing historical data retrieval in custom datafeeds requires a thorough understanding of the TVDatafeed class and its methods. The resolve_symbol and getBars methods are fundamental to providing symbol metadata and historical OHLCV data to TradingView charts. Proper implementation involves correctly formatting symbol information with TVSymbolInfo, structuring historical data with TVBar, and handling the complete workflow from request to response. The BADatafeed example demonstrates best practices for cryptocurrency data integration, which can be adapted for other data sources. Performance optimization through caching and proper error handling are essential for a robust implementation. Integration with the TVBridge ensures seamless data synchronization between the Python backend and TradingView frontend, providing a smooth user experience.