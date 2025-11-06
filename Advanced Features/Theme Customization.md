# Theme Customization

<cite>
**Referenced Files in This Document**   
- [TVCustomThemes.py](file://pytradingview/core/TVCustomThemes.py)
- [TVWidget.py](file://pytradingview/core/TVWidget.py)
- [TVWidgetConfig.py](file://pytradingview/core/TVWidgetConfig.py)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Theme Management API Overview](#theme-management-api-overview)
3. [Switching Predefined Themes](#switching-predefined-themes)
4. [Creating and Managing Custom Themes](#creating-and-managing-custom-themes)
5. [Fine-Grained Styling with Overrides](#fine-grained-styling-with-overrides)
6. [External CSS Integration](#external-css-integration)
7. [Runtime Theme Value Retrieval](#runtime-theme-value-retrieval)
8. [Synchronization Across Components](#synchronization-across-components)
9. [Performance Considerations](#performance-considerations)
10. [Best Practices](#best-practices)

## Introduction

PyTradingView provides a comprehensive theme customization system that allows developers to control the visual appearance of TradingView charts through multiple approaches. The system supports switching between predefined themes, creating custom color schemes, applying fine-grained styling overrides, and integrating external CSS stylesheets. This documentation covers the complete theme customization capabilities, including the `changeTheme()` method for theme switching, the `TVCustomThemes` API for managing custom themes, the `applyOverrides()` method for targeted styling changes, and supporting methods for external CSS integration and runtime theme value retrieval.

**Section sources**
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L110-L125)
- [TVCustomThemes.py](file://pytradingview/core/TVCustomThemes.py#L14-L53)

## Theme Management API Overview

The theme customization system in PyTradingView consists of several interconnected components that provide different levels of control over chart appearance. The primary entry point is the `TVWidget` class, which provides the `changeTheme()` method for switching between predefined themes and accessing the `TVCustomThemes` API for custom theme management. The `TVCustomThemes` class enables programmatic creation, application, and removal of custom color schemes, while the `applyOverrides()` method allows for fine-grained styling of specific chart elements without changing the entire theme.

```mermaid
classDiagram
class TVWidget {
+changeTheme(theme_name, options, callback) void
+applyOverrides(overrides) void
+addCustomCSSFile(url) void
+getCSSCustomPropertyValue(name) str
+customThemes() TVCustomThemes
}
class TVCustomThemes {
+applyCustomThemes(customThemes, callback) void
+resetCustomThemes(callback) void
}
TVWidget --> TVCustomThemes : "provides"
```

**Diagram sources**
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L110-L136)
- [TVCustomThemes.py](file://pytradingview/core/TVCustomThemes.py#L14-L53)

**Section sources**
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L24-L800)
- [TVCustomThemes.py](file://pytradingview/core/TVCustomThemes.py#L14-L53)

## Switching Predefined Themes

The `changeTheme()` method allows switching between predefined themes such as "Light" and "Dark". This method accepts the theme name as a required parameter, with optional configuration options and a callback function that executes after the theme change completes. The callback is useful for handling asynchronous theme changes and ensuring that subsequent operations wait for the theme transition to finish.

```mermaid
sequenceDiagram
participant Application
participant TVWidget
participant Frontend
Application->>TVWidget : changeTheme("Dark", callback=theme_changed)
TVWidget->>Frontend : Call changeTheme method
Frontend-->>TVWidget : Theme change initiated
TVWidget->>Application : Execute callback function
Application->>TVWidget : Continue with theme-dependent operations
```

**Diagram sources**
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L110-L125)
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L126-L136)

**Section sources**
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L110-L136)

## Creating and Managing Custom Themes

The `TVCustomThemes` API provides programmatic control over custom color schemes. Developers can create custom themes by defining a dictionary of theme properties and applying them using the `applyCustomThemes()` method. Custom themes can include various visual properties such as background colors, text colors, and element-specific styling. The API also provides a `resetCustomThemes()` method to remove custom themes and revert to default styling.

```mermaid
flowchart TD
Start([Start]) --> DefineTheme["Define Custom Theme Dictionary"]
DefineTheme --> ApplyTheme["Call applyCustomThemes()"]
ApplyTheme --> CheckResult{"Success?"}
CheckResult --> |Yes| ThemeApplied["Custom Theme Applied"]
CheckResult --> |No| HandleError["Handle Error"]
HandleError --> ThemeApplied
ThemeApplied --> End([End])
```

**Diagram sources**
- [TVCustomThemes.py](file://pytradingview/core/TVCustomThemes.py#L19-L27)
- [TVCustomThemes.py](file://pytradingview/core/TVCustomThemes.py#L37-L45)

**Section sources**
- [TVCustomThemes.py](file://pytradingview/core/TVCustomThemes.py#L14-L53)

## Fine-Grained Styling with Overrides

For targeted styling changes without full theme switching, the `applyOverrides()` method allows modification of specific chart properties. This approach is useful for dynamically changing individual elements such as chart backgrounds, text colors, or grid styles while maintaining the overall theme. Overrides are applied immediately without reloading the chart, making them suitable for responsive design and user-driven styling adjustments.

```mermaid
classDiagram
class ThemeOverrideExample {
+chart_background : "#1E1E1E"
+pane_background : "#252525"
+scales_background : "#1E1E1E"
+symbol : "BTCUSDT"
+interval : "1D"
+timezone : "Asia/Shanghai"
}
```

**Diagram sources**
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L77-L86)

**Section sources**
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L77-L86)

## External CSS Integration

The `addCustomCSSFile()` method enables loading external CSS stylesheets to extend or override the default styling. This feature is particularly useful for integrating with existing CSS frameworks, applying complex styling rules, or maintaining consistent branding across applications. CSS files can be loaded from absolute URLs or relative paths to the static folder, allowing for flexible deployment configurations.

**Section sources**
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L66-L75)

## Runtime Theme Value Retrieval

The `getCSSCustomPropertyValue()` method allows retrieval of current CSS custom property values at runtime. This capability is essential for dynamic theme synchronization, where components need to adapt their appearance based on the current theme settings. By querying specific CSS variables, applications can ensure visual consistency across different chart elements and custom components.

**Section sources**
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L396-L408)

## Synchronization Across Components

To maintain visual consistency when theme changes occur, applications should implement synchronization mechanisms that update all related components. This can be achieved through event listeners, callback functions, or state management patterns that propagate theme changes throughout the application. The callback parameter in theme-changing methods provides a built-in mechanism for handling asynchronous updates and ensuring that dependent components are updated after theme transitions complete.

**Section sources**
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L110-L136)
- [TVCustomThemes.py](file://pytradingview/core/TVCustomThemes.py#L19-L27)

## Performance Considerations

Frequent theme changes can impact application performance, particularly when involving complex styling rules or large numbers of chart elements. To optimize performance, consider the following guidelines:
- Batch multiple styling changes together rather than applying them individually
- Use `applyOverrides()` for targeted changes instead of full theme switches when possible
- Minimize the use of external CSS files with complex selectors
- Implement theme change debouncing for user-driven theme selection
- Cache theme configurations to avoid redundant processing

**Section sources**
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L77-L86)
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L110-L125)

## Best Practices

When implementing theme customization in PyTradingView applications, follow these best practices:
- Use the `TVWidgetConfig` class to manage theme-related configuration with proper defaults
- Implement error handling for theme application failures
- Provide visual feedback during theme transitions
- Test custom themes across different chart types and data densities
- Document custom theme properties for team collaboration
- Consider accessibility requirements when designing color schemes
- Use semantic naming for custom themes to improve maintainability

**Section sources**
- [TVWidgetConfig.py](file://pytradingview/core/TVWidgetConfig.py#L23-L33)
- [TVWidget.py](file://pytradingview/core/TVWidget.py#L110-L136)