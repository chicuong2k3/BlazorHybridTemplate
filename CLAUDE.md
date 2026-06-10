# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

.NET 10 MAUI Blazor Hybrid application template. Runs Blazor web UI inside a native MAUI shell targeting Android, iOS, MacCatalyst, and Windows.

## Build & Run Commands

```bash
# Build for all platforms
dotnet build

# Build for a specific platform
dotnet build -f net10.0-windows10.0.19041.0
dotnet build -f net10.0-android
dotnet build -f net10.0-ios
dotnet build -f net10.0-maccatalyst

# Run on Windows
dotnet build -t:Run -f net10.0-windows10.0.19041.0

# Run on Android (requires emulator/device)
dotnet build -t:Run -f net10.0-android

# Restore packages
dotnet restore

# Clean build artifacts
dotnet clean
```

No test project exists in this template.

## Architecture

**Entry point:** `MauiProgram.cs` — creates the MAUI app builder, registers BlazorWebView services, and configures fonts/logging.

**Native shell layer:**
- `App.xaml` / `App.xaml.cs` — sets `MainPage` as the root window
- `MainPage.xaml` / `MainPage.xaml.cs` — hosts the `BlazorWebView` component that bridges native and web

**Blazor layer (inside `Components/`):**
- `Routes.razor` — Blazor router configuration
- `_Imports.razor` — global `@using` directives for all Razor components
- `Layout/MainLayout.razor` — root layout component
- `Layout/NavMenu.razor` — sidebar navigation
- `Pages/` — routable page components (Home, Counter, Weather, NotFound)

**Platform-specific code:** `Platforms/` contains per-platform manifests and entry points (Android `MainActivity`, iOS `AppDelegate`, Windows `App`).

**Web assets:** `wwwroot/` holds static files (CSS, JS) served by the BlazorWebView.

## Key Configuration

- `BlazorHybridTemplate.csproj` — targets `net10.0-android`, `net10.0-ios`, `net10.0-maccatalyst`, `net10.0-windows10.0.19041.0`
- Uses `Microsoft.AspNetCore.Components.WebView.Maui` for the BlazorWebView integration
- XAML source generation enabled via `<MauiXamlInflator>SourceGen</MauiXamlInflator>` for faster builds
- Windows packaged as unpackaged (`<WindowsPackageType>None</WindowsPackageType>`)
- Minimum OS versions: Android API 24, iOS/macCatalyst 15.0, Windows 10.0.17763.0
