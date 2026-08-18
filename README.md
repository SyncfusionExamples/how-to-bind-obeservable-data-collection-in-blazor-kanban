# How to Bind Observable Data Collection in Blazor Kanban

A concise Blazor sample demonstrating how to bind an observable data collection to the [Blazor Kanban](https://www.syncfusion.com/gantt-sdk/blazor-kanban-board) component. The sample shows how the Kanban board automatically reflects additions, deletions, and updates when using an observable collection as the data source.

## Overview

Use this project to learn how to integrate `ObservableCollection<T>` (or similar observable patterns) with the Blazor Kanban component so UI updates occur automatically when the collection changes. This is useful for real-time updates or local in-memory editing scenarios.

## Features

- Automatic UI updates when the data collection changes
- Examples for add, update, and delete operations bound to the Kanban board
- Pattern for integrating observable collections with Blazor and Syncfusion components

## Getting Started

### Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) or later
* [Visual Studio Code](https://code.visualstudio.com/)

### Clone the repository

```bash
git clone https://github.com/SyncfusionExamples/how-to-bind-obeservable-data-collection-in-blazor-kanban.git
cd how-to-bind-obeservable-data-collection-in-blazor-kanban
```

### Run with Visual Studio

1. Open the solution file using Visual Studio 2022 or later.
2. Restore the NuGet packages by rebuilding the solution.
3. Build the project to ensure there are no compilation errors.
4. Run the project.

### Run with .NET CLI

```bash
# Restore dependencies
dotnet restore

# Run the project
dotnet run
```

## References

**Documentation**: https://help.syncfusion.com/gantt-sdk/blazor/kanban/data-binding#binding-with-observable-collection

**Online example**: https://blazor.syncfusion.com/demos/kanban/observable?theme=fluent2

## Troubleshooting & support

If you encounter issues, confirm that packages are restored, the project builds, and the license key is registered correctly. For more details about Syncfusion components consult the Syncfusion Blazor documentation.
