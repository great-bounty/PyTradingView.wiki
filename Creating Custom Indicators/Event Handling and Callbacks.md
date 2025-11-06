# Event Handling and Callbacks

<cite>
**Referenced Files in This Document**   
- [indicator_base.py](file://pytradingview/indicators/indicator_base.py)
- [TVEventBus.py](file://pytradingview/core/TVEventBus.py)
- [runtime_mixin.py](file://pytradingview/indicators/engine/runtime_mixin.py)
- [drawing_mixin.py](file://pytradingview/indicators/engine/drawing_mixin.py)
- [manager_mixin.py](file://pytradingview/indicators/engine/manager_mixin.py)
- [config_mixin.py](file://pytradingview/indicators/engine/config_mixin.py)
- [chart_context.py](file://pytradingview/indicators/engine/chart_context.py)
</cite>

## Table of Contents
1. [Lifecycle Callback Methods](#lifecycle-callback-methods)
2. [EventBus System and Component Coordination](#eventbus-system-and-component-coordination)
3. [Indicator Execution Flow and Data Processing](#indicator-execution-flow-and-data-processing)
4. [Configuration Changes and recalculate_and_redraw Method](#configuration-changes-and-recalculate_and_redraw-method)
5. [Error Handling in Indicator Execution](#error-handling-in-indicator-execution)
6. [Common Issues and Solutions](#common-issues-and-solutions)
7. [Performance Considerations](#performance-considerations)

## Lifecycle Callback Methods

The indicator lifecycle is managed through a series of callback methods defined in the `TVIndicator` base class. These callbacks provide hooks at critical execution points, enabling indicators to perform initialization, data processing, calculation, and cleanup operations.

The primary lifecycle callbacks include:

- `on_init`: Called when an indicator is initialized with a widget and chart context. This method sets up internal references and retrieves the indicator's configuration.
- `on_data_loaded`: Invoked after market data has been successfully loaded into the system. This callback receives the complete DataFrame of OHLC data.
- `on_calculate_start` and `on_calculate_end`: Mark the beginning and end of the calculation phase, respectively. These callbacks are useful for performance monitoring and state management.
- `on_draw_start` and `on_draw_end`: Triggered before and after drawing operations, allowing for preparation and cleanup of visual elements.
- `on_destroy`: Called when an indicator is deactivated or destroyed, providing an opportunity for resource cleanup.

These callbacks are automatically invoked by the indicator engine during the execution flow, ensuring consistent behavior across all indicators.

**Section sources**
- [indicator_base.py](file://pytradingview/indicators/indicator_base.py#L189-L249)

## EventBus System and Component Coordination

The TVEngine uses the EventBus system to coordinate events between components and trigger indicator callbacks. The EventBus implements a publish-subscribe pattern, allowing components to communicate without direct dependencies.

The `EventBus` class is a singleton that manages event subscriptions and publications. It defines various event types through the `EventType` enum, including:

- Widget lifecycle events (WIDGET_CREATED, WIDGET_READY, WIDGET_DESTROYED)
- Chart events (CHART_READY, CHART_DATA_LOADED, CHART_DATA_EXPORTED)
- Indicator events (INDICATOR_LOADED, INDICATOR_ACTIVATED, INDICATOR_DEACTIVATED)
- Bridge events (BRIDGE_STARTED, BRIDGE_CONNECTED, BRIDGE_DISCONNECTED)

Components subscribe to specific event types by registering callback functions. When an event is published, the EventBus asynchronously invokes all registered callbacks for that event type. This decoupled architecture enables flexible component interaction and supports the event-driven nature of the indicator system.

For example, when a chart is ready, the system publishes a `CHART_READY` event. The indicator engine subscribes to this event and responds by initializing all active indicators on that chart, as shown in the `_on_chart_ready_event` method.

```mermaid
graph TD
A[Widget] --> |Publishes| B[EventBus]
C[Chart] --> |Publishes| B
D[Indicator Engine] --> |Subscribes to| B
E[Other Components] --> |Subscribes to| B
B --> |Notifies| D
B --> |Notifies| E
```

**Diagram sources **
- [TVEventBus.py](file://pytradingview/core/TVEventBus.py#L18-L39)
- [runtime_mixin.py](file://pytradingview/indicators/engine/runtime_mixin.py#L162-L175)

**Section sources**
- [TVEventBus.py](file://pytradingview/core/TVEventBus.py#L18-L39)
- [runtime_mixin.py](file://pytradingview/indicators/engine/runtime_mixin.py#L162-L175)

## Indicator Execution Flow and Data Processing

The indicator execution flow follows a well-defined sequence from data loading through calculation to drawing. This process is coordinated by the indicator engine and triggered by events in the system.

When data is loaded for a chart, the `on_data_loaded_callback` is invoked. This callback first initializes all active indicators on the chart by calling their `on_init` method. It then exports the chart data and processes it through the `run_indicators_for_chart` method.

The `run_indicators_for_chart` method orchestrates the execution of all indicators on a specific chart. For each indicator, it follows this sequence:
1. Calls `on_data_loaded` with the DataFrame
2. Invokes `on_calculate_start` to mark the beginning of calculation
3. Executes the indicator's `calculate` method to generate signals and drawables
4. Calls `on_calculate_end` with the results
5. If a chart context exists, proceeds to drawing operations

The drawing process is handled by the `_draw_indicator` method, which first calls `on_draw_start`, then determines whether to use custom drawing logic (if the indicator overrides the `draw` method) or the default drawing implementation. After drawing is complete, it calls `on_draw_end`.

```mermaid
sequenceDiagram
participant Chart as TVChart
participant Engine as TVEngine
participant Indicator as TVIndicator
Chart->>Engine : onDataLoaded()
Engine->>Engine : on_data_loaded_callback()
Engine->>Indicator : on_init()
Engine->>Chart : exportData()
Chart->>Engine : Data Exported
Engine->>Indicator : on_data_loaded(df)
Engine->>Indicator : on_calculate_start()
Indicator->>Indicator : calculate(df)
Engine->>Indicator : on_calculate_end(signals, drawables)
Engine->>Indicator : on_draw_start()
Engine->>Indicator : draw() or _default_draw()
Engine->>Indicator : on_draw_end()
```

**Diagram sources **
- [runtime_mixin.py](file://pytradingview/indicators/engine/runtime_mixin.py#L306-L343)
- [drawing_mixin.py](file://pytradingview/indicators/engine/drawing_mixin.py#L56-L95)

**Section sources**
- [runtime_mixin.py](file://pytradingview/indicators/engine/runtime_mixin.py#L306-L343)
- [drawing_mixin.py](file://pytradingview/indicators/engine/drawing_mixin.py#L56-L95)

## Configuration Changes and recalculate_and_redraw Method

The `recalculate_and_redraw` method plays a crucial role in responding to configuration changes. When an indicator's parameters or style settings are modified, this method ensures that the indicator is properly recalculated and redrawn to reflect the new configuration.

This method is typically called after configuration updates through methods like `update_config`, `update_input_value`, or `update_style`. These configuration changes set the `_needs_recalculate` flag to `True`, signaling that the indicator requires recalculation.

The `recalculate_and_redraw` method follows a specific sequence:
1. Validates that cached data is available
2. Calls `on_calculate_start` to begin the calculation process
3. Executes the `calculate` method with the cached data
4. Calls `on_calculate_end` with the new results
5. Clears existing drawings with `clear_all_drawings`
6. Calls `on_draw_start` to begin drawing
7. Executes either custom or default drawing logic
8. Calls `on_draw_end` to complete drawing
9. Resets the `_needs_recalculate` flag to `False`

This method ensures that configuration changes are properly propagated through the indicator pipeline, maintaining data consistency and visual accuracy.

**Section sources**
- [indicator_base.py](file://pytradingview/indicators/indicator_base.py#L366-L404)
- [config_mixin.py](file://pytradingview/indicators/engine/config_mixin.py#L192-L211)

## Error Handling in Indicator Execution

Error handling in the `_run_indicator` method (implemented as `run_indicators_for_chart`) is designed to ensure system stability even when individual indicators fail. The method wraps each indicator's execution in a try-except block, preventing exceptions from propagating and disrupting the entire processing pipeline.

When an indicator fails during execution, the system:
1. Catches the exception and logs it with full traceback
2. Records the failure in the results dictionary with the error message
3. Continues processing subsequent indicators

This fault-tolerant approach allows the system to provide partial results even when some indicators are malfunctioning. The error information is included in the response, enabling clients to identify and address specific issues.

Additionally, the system implements proper cleanup during deactivation through the `on_destroy` callback. When an indicator is deactivated, the engine calls this method, allowing the indicator to perform necessary cleanup operations before being removed from the chart context.

**Section sources**
- [drawing_mixin.py](file://pytradingview/indicators/engine/drawing_mixin.py#L95-L101)
- [manager_mixin.py](file://pytradingview/indicators/engine/manager_mixin.py#L129-L136)

## Common Issues and Solutions

Several common issues can arise in event handling and callback systems, particularly in high-frequency trading environments. These include callback timing problems and race conditions.

Timing issues can occur when events are processed out of sequence or when callbacks are invoked before their dependencies are ready. The system addresses this through proper event ordering and context validation. For example, the `on_data_loaded_callback` verifies that the chart context exists before proceeding with indicator initialization.

Race conditions may occur in multi-chart scenarios when layout changes trigger concurrent operations. The system mitigates this through the `_cleanup_all_charts` method, which systematically deactivates all indicators and clears contexts before reinitializing charts. This sequential cleanup prevents conflicts between old and new chart states.

Another potential issue is memory leaks from improperly managed event subscriptions. The system prevents this by clearing all chart contexts during layout changes and ensuring that the `on_destroy` callback is called for each indicator, allowing for proper resource cleanup.

**Section sources**
- [runtime_mixin.py](file://pytradingview/indicators/engine/runtime_mixin.py#L272-L300)
- [manager_mixin.py](file://pytradingview/indicators/engine/manager_mixin.py#L117-L136)

## Performance Considerations

Performance optimization is critical for minimizing callback overhead in high-frequency scenarios. Several strategies are employed to ensure efficient event handling:

1. **Batched Operations**: The system processes all indicators on a chart in a single execution cycle rather than making individual calls, reducing function call overhead.

2. **Efficient Event Distribution**: The EventBus uses asynchronous task gathering to invoke multiple callbacks concurrently, maximizing throughput.

3. **Data Caching**: Indicators cache their input data and calculation results, avoiding redundant data loading and processing when possible.

4. **Selective Recalculation**: The `_needs_recalculate` flag ensures that indicators only recalculate when necessary, preventing unnecessary computation.

5. **Direct Timestamp Usage**: The system uses timestamps directly in `TVSignal` and `TVDrawable` objects, eliminating the need for bar index lookups and improving drawing performance by approximately 40%.

6. **Connection Management**: The system efficiently manages WebSocket connections through the `TVObjectPool`, releasing unused objects and maintaining connection health.

These optimizations ensure that the event handling system can maintain high performance even under heavy load, making it suitable for real-time trading applications.

**Section sources**
- [indicator_base.py](file://pytradingview/indicators/indicator_base.py#L127-L132)
- [drawing_mixin.py](file://pytradingview/indicators/engine/drawing_mixin.py#L240-L242)
- [TVObjectPool.py](file://pytradingview/core/TVObjectPool.py#L116-L130)