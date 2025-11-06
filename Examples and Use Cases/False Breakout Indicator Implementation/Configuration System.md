# Configuration System

<cite>
**Referenced Files in This Document**   
- [false_breakout_indicator.py](file://examples/indicators/false_breakout_indicator.py)
- [indicator_config.py](file://pytradingview/indicators/indicator_config.py)
- [indicator_base.py](file://pytradingview/indicators/indicator_base.py)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Configuration System Architecture](#configuration-system-architecture)
3. [Input Configuration](#input-configuration)
4. [Style Configuration](#style-configuration)
5. [Configuration Validation and Management](#configuration-validation-and-management)
6. [Practical Configuration Examples](#practical-configuration-examples)
7. [Common Configuration Pitfalls](#common-configuration-pitfalls)
8. [Configuration Tuning Recommendations](#configuration-tuning-recommendations)
9. [Extending the Configuration System](#extending-the-configuration-system)
10. [Conclusion](#conclusion)

## Introduction

The FalseBreakoutIndicator's configuration system provides a comprehensive framework for defining user-configurable inputs and visual styles. This system enables users to customize indicator behavior and appearance through a structured configuration interface. The core of this system is the `get_config` method, which returns an `IndicatorConfig` object containing input definitions and style definitions. This document thoroughly explains the implementation of this configuration system, focusing on how it defines and structures user-configurable parameters and visual elements.

**Section sources**
- [false_breakout_indicator.py](file://examples/indicators/false_breakout_indicator.py#L42-L387)

## Configuration System Architecture

The configuration system is built on a hierarchical architecture that separates input parameters from visual styles. The `IndicatorConfig` class serves as the foundation, containing two primary components: inputs and styles. Input parameters control the indicator's calculation logic, while style definitions determine its visual presentation. This separation allows for independent modification of behavior and appearance.

The system leverages the `InputDefinition` and `StyleDefinition` classes to define configuration elements. Each input parameter is defined with properties such as ID, display name, type, default value, and validation rules. Similarly, style definitions include properties for color, line width, line style, and visibility. The configuration is organized into logical groups, with input parameters categorized under "Main Settings" and "Advanced Smoothing", while styles are grouped under "Signals".

```mermaid
classDiagram
class IndicatorConfig {
+str name
+str version
+str description
+str author
+bool enabled
+bool debug
+List[InputDefinition] inputs
+List[StyleDefinition] styles
+get_input_value(input_id) Any
+set_input_value(input_id, value) Tuple[bool, str]
+get_style(style_id) StyleDefinition
+update_style(style_id, **kwargs) Tuple[bool, str]
}
class InputDefinition {
+str id
+str display_name
+InputType type
+Any default_value
+Any value
+str tooltip
+List[InputOption] options
+Optional[int,float] min_value
+Optional[int,float] max_value
+str group
+validate() Tuple[bool, str]
}
class StyleDefinition {
+str id
+str display_name
+str color
+int line_width
+int line_style
+int transparency
+bool visible
+str group
+validate() Tuple[bool, str]
}
class InputType {
+INTEGER
+FLOAT
+BOOLEAN
+STRING
+COLOR
+OPTIONS
+SOURCE
}
class InputOption {
+str label
+Any value
}
IndicatorConfig --> InputDefinition : "contains"
IndicatorConfig --> StyleDefinition : "contains"
InputDefinition --> InputType : "uses"
InputDefinition --> InputOption : "contains"
```

**Diagram sources**
- [indicator_config.py](file://pytradingview/indicators/indicator_config.py#L224-L487)
- [false_breakout_indicator.py](file://examples/indicators/false_breakout_indicator.py#L42-L387)

**Section sources**
- [indicator_config.py](file://pytradingview/indicators/indicator_config.py#L1-L488)
- [false_breakout_indicator.py](file://examples/indicators/false_breakout_indicator.py#L42-L387)

## Input Configuration

### InputDefinition Structure

The `InputDefinition` class defines the structure and behavior of user-configurable input parameters. Each input parameter is characterized by several key properties that determine its behavior in the user interface and its validation rules. The system supports multiple input types through the `InputType` enumeration, including INTEGER, FLOAT, BOOLEAN, STRING, COLOR, OPTIONS, and SOURCE.

```mermaid
classDiagram
class InputDefinition {
+str id
+str display_name
+InputType type
+Any default_value
+Any value
+str tooltip
+List[InputOption] options
+Optional[int,float] min_value
+Optional[int,float] max_value
+str group
+validate() Tuple[bool, str]
}
class InputType {
+INTEGER
+FLOAT
+BOOLEAN
+STRING
+COLOR
+OPTIONS
+SOURCE
}
InputDefinition --> InputType : "uses"
```

**Diagram sources**
- [indicator_config.py](file://pytradingview/indicators/indicator_config.py#L42-L160)

### Core Input Parameters

#### Period Configuration
The `period` parameter defines the lookback period for detecting new highs and lows. With an ID of "period", this integer input has a default value of 20, a minimum value of 2, and a maximum value of 100. It is categorized under the "Main Settings" group and displayed as "False Breakout Period" in the user interface. This parameter directly affects the sensitivity of the indicator, with larger values making the indicator less sensitive to short-term price movements.

#### Minimum Period Configuration
The `min_period` parameter, identified by the ID "min_period", sets the minimum number of bars between consecutive breakouts. This integer input has a default value of 5, a minimum value of 0, and a maximum value of 100. Displayed as "New Breakout within minimum X bars" in the UI, this parameter controls the frequency of signals. Lower values result in more frequent signals, while higher values filter out closely spaced breakouts.

#### Maximum Period Configuration
The `max_period` parameter, with ID "max_period", determines the validity period of a false breakout signal. This integer input has a default value of 5, a minimum value of 1, and a maximum value of 100. Displayed as "Signal valid for X bars" in the interface, this parameter controls how long a signal remains active. Higher values extend the signal duration, potentially generating more trading opportunities.

#### Moving Average Type Configuration
The `ma_type` parameter, identified by the ID "ma_type", allows users to select the smoothing algorithm applied to the indicator calculations. This options-type input has a default value of "💎" (diamond/no smoothing) and provides three choices: "Diamond" (💎), "WMA" (Weighted Moving Average), and "HMA" (Hull Moving Average). The options are presented as `InputOption` instances with display labels and corresponding values. This parameter is crucial for filtering noise and adjusting the indicator's responsiveness.

#### Moving Average Length Configuration
The `ma_length` parameter, with ID "ma_length", sets the period for the selected moving average smoothing. This integer input has a default value of 10, a minimum value of 1, and a maximum value of 100. Displayed as "Smoothing Length" in the UI, this parameter controls the degree of smoothing applied to the indicator calculations. Longer periods result in smoother outputs but introduce more lag.

#### Aggressive Mode Configuration
The `aggressive` parameter, identified by the ID "aggressive", is a boolean input that enables a more sensitive detection mode. With a default value of False, this parameter is displayed as "Aggressive" in the user interface. When enabled, the indicator uses an alternative detection logic that may generate more signals by considering different price relationships in the calculation of highest and lowest values.

**Section sources**
- [false_breakout_indicator.py](file://examples/indicators/false_breakout_indicator.py#L67-L137)

## Style Configuration

### StyleDefinition Structure

The `StyleDefinition` class defines the visual appearance of the indicator's output elements. Each style definition includes properties for color, line width, line style, transparency, and visibility. These properties are used to render signals and graphical elements on the chart. The system supports multiple style definitions, allowing different visual treatments for various types of signals.

```mermaid
classDiagram
class StyleDefinition {
+str id
+str display_name
+str color
+int line_width
+int line_style
+int transparency
+bool visible
+str group
+validate() Tuple[bool, str]
}
```

**Diagram sources**
- [indicator_config.py](file://pytradingview/indicators/indicator_config.py#L163-L221)

### Signal Style Definitions

#### False Breakout Up Style
The `false_breakout_up` style definition controls the appearance of upward false breakout signals. With an ID of "false_breakout_up", this style is displayed as "False Breakout Up" in the user interface. It uses a red color (#f23645), a line width of 2, a solid line style (0), and has 0% transparency. The style is visible by default and is categorized under the "Signals" group. This style is applied to sell signals, which are generated when a price breaks below a previous low and then reverses upward.

#### False Breakout Down Style
The `false_breakout_down` style definition controls the appearance of downward false breakout signals. With an ID of "false_breakout_down", this style is displayed as "False Breakout Down" in the user interface. It uses a green color (#6ce5a0), a line width of 2, a solid line style (0), and has 0% transparency. The style is visible by default and is categorized under the "Signals" group. This style is applied to buy signals, which are generated when a price breaks above a previous high and then reverses downward.

**Section sources**
- [false_breakout_indicator.py](file://examples/indicators/false_breakout_indicator.py#L142-L163)

## Configuration Validation and Management

### Input Validation System

The configuration system includes a comprehensive validation mechanism to ensure that user inputs are within acceptable ranges and conform to expected types. The `validate` method of the `InputDefinition` class performs type checking and range validation based on the input's type and defined constraints. For integer and float types, the method checks that values fall within the specified minimum and maximum bounds. For boolean types, it verifies that the value is indeed a boolean. For color types, it validates the format (must start with # and have 4 or 7 characters). For options types, it ensures the selected value is one of the available options.

```mermaid
flowchart TD
Start([Input Validation]) --> TypeCheck["Determine Input Type"]
TypeCheck --> IntegerCheck{"Type is INTEGER?"}
IntegerCheck --> |Yes| IntegerValidation["Validate integer type, min_value, max_value"]
TypeCheck --> FloatCheck{"Type is FLOAT?"}
FloatCheck --> |Yes| FloatValidation["Validate float type, min_value, max_value"]
TypeCheck --> BooleanCheck{"Type is BOOLEAN?"}
BooleanCheck --> |Yes| BooleanValidation["Validate boolean type"]
TypeCheck --> StringCheck{"Type is STRING?"}
StringCheck --> |Yes| StringValidation["Validate string type"]
TypeCheck --> ColorCheck{"Type is COLOR?"}
ColorCheck --> |Yes| ColorValidation["Validate color format (#RGB or #RRGGBB)"]
TypeCheck --> OptionsCheck{"Type is OPTIONS?"}
OptionsCheck --> |Yes| OptionsValidation["Validate value is in options list"]
TypeCheck --> SourceCheck{"Type is SOURCE?"}
SourceCheck --> |Yes| SourceValidation["Validate value is valid data source"]
IntegerValidation --> End([Validation Complete])
FloatValidation --> End
BooleanValidation --> End
StringValidation --> End
ColorValidation --> End
OptionsValidation --> End
SourceValidation --> End
```

**Diagram sources**
- [indicator_config.py](file://pytradingview/indicators/indicator_config.py#L91-L144)

### Configuration Management Methods

The `IndicatorConfig` class provides several methods for managing and modifying configuration values at runtime. The `get_input_value` method retrieves the current value of a specified input parameter by its ID. The `set_input_value` method updates a parameter's value, performing validation before applying the change and restoring the previous value if validation fails. The `set_input_values` method allows batch updates of multiple input parameters, returning a list of any errors encountered.

For style management, the `get_style` method retrieves a style definition by its ID, while the `update_style` method modifies one or more properties of a style. Both methods include validation to ensure that updated values are valid and trigger callbacks when changes are successfully applied. The `validate_all` method checks all input parameters and styles for validity, returning a comprehensive list of any errors.

**Section sources**
- [indicator_config.py](file://pytradingview/indicators/indicator_config.py#L258-L368)

## Practical Configuration Examples

### Conservative Configuration Profile
A conservative configuration profile might use a longer period (30), higher minimum period (8), and shorter signal validity (3) to reduce the number of signals and focus on higher-quality breakouts. This profile would use HMA smoothing with a length of 15 to filter out noise while maintaining responsiveness. The aggressive mode would be disabled to avoid overly sensitive detection.

### Aggressive Configuration Profile
An aggressive configuration profile would use a shorter period (10), lower minimum period (2), and longer signal validity (8) to capture more trading opportunities. This profile might use no smoothing (diamond) to maximize responsiveness to price movements, with a smoothing length of 5 if smoothing is desired. The aggressive mode would be enabled to detect more potential breakout scenarios.

### Trend-Following Configuration Profile
A trend-following configuration profile would use moderate values (period: 25, min_period: 6, max_period: 6) with WMA smoothing of length 12. This profile balances sensitivity with filtering, aiming to capture significant breakouts while avoiding excessive noise. The aggressive mode would typically be disabled to maintain a more conservative approach.

**Section sources**
- [false_breakout_indicator.py](file://examples/indicators/false_breakout_indicator.py#L55-L165)

## Common Configuration Pitfalls

### Invalid Parameter Combinations
One common pitfall is setting the `min_period` value greater than or equal to the `period` value, which can lead to contradictory logic in the breakout detection algorithm. Another issue is setting the `max_period` value too high relative to the chart's time frame, which may result in signals remaining active for an impractical duration.

### Over-Smoothing Issues
Using excessive smoothing (long MA length with HMA or WMA) can introduce significant lag, causing the indicator to respond slowly to actual price movements. This can result in missed trading opportunities or delayed signal generation. Conversely, using no smoothing in volatile markets may generate excessive noise and false signals.

### Visibility Conflicts
Disabling the visibility of both signal styles while keeping the indicator enabled can result in a situation where signals are generated but not displayed, leading to confusion about the indicator's operation. Similarly, setting transparency to 100% effectively hides the visual elements while still consuming processing resources.

**Section sources**
- [false_breakout_indicator.py](file://examples/indicators/false_breakout_indicator.py#L247-L250)
- [indicator_config.py](file://pytradingview/indicators/indicator_config.py#L196-L208)

## Configuration Tuning Recommendations

### Market Condition Adjustments
For trending markets, longer periods (25-35) with moderate smoothing (WMA length 10-15) are recommended to avoid whipsaws. In ranging markets, shorter periods (15-20) with minimal smoothing may be more effective for capturing breakouts from consolidation patterns. High-volatility assets may benefit from longer periods and stronger smoothing to filter out noise, while low-volatility assets can use shorter periods for increased sensitivity.

### Asset Type Considerations
Cryptocurrencies and other highly volatile assets typically require more conservative settings with longer periods (30+) and stronger smoothing (HMA with length 15+) to avoid false signals from price spikes. Traditional stocks and less volatile assets can use more aggressive settings with shorter periods (15-25) and lighter smoothing. Forex pairs often benefit from moderate settings that balance responsiveness with filtering.

### Timeframe Scaling
Configuration parameters should be scaled according to the chart timeframe. On shorter timeframes (1-15 minutes), shorter periods (10-20) are appropriate, while longer timeframes (daily-weekly) require longer periods (30-50) to capture meaningful breakouts. The smoothing length should be proportionally adjusted to maintain consistent filtering characteristics across timeframes.

**Section sources**
- [false_breakout_indicator.py](file://examples/indicators/false_breakout_indicator.py#L200-L205)

## Extending the Configuration System

### Adding New Input Parameters
To extend the configuration system with new input parameters, developers can add additional `InputDefinition` instances to the `inputs` list in the `get_config` method. Each new parameter should have a unique ID, appropriate type, sensible default and range values, and clear display information. The parameter should be integrated into the calculation logic in the `calculate` method.

### Creating Additional Style Definitions
New visual elements can be supported by adding `StyleDefinition` instances to the `styles` list. Each style should have a unique ID, descriptive display name, and appropriate visual properties. The new style must be referenced in the calculation logic when creating `TVDrawable` objects for the corresponding visual elements.

### Custom Validation Logic
While the base system provides standard validation, developers can implement custom validation logic by overriding the `validate` method of `InputDefinition` or by adding validation checks in the `calculate` method before performing computations. This allows for complex validation rules that consider relationships between multiple parameters.

**Section sources**
- [false_breakout_indicator.py](file://examples/indicators/false_breakout_indicator.py#L55-L165)
- [indicator_config.py](file://pytradingview/indicators/indicator_config.py#L91-L144)

## Conclusion

The FalseBreakoutIndicator's configuration system provides a robust and flexible framework for customizing indicator behavior and appearance. Through the `get_config` method and the `IndicatorConfig` class, users can adjust key parameters such as period, minimum period, maximum period, smoothing type and length, and aggressive mode to suit different market conditions and trading styles. The system's clear separation of input parameters and visual styles, combined with comprehensive validation and management methods, enables both novice and experienced users to effectively configure the indicator for their specific needs. By understanding the purpose and impact of each configuration option, traders can optimize the indicator's performance across various assets and market environments.