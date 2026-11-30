# How to Bind Observable Data Collection in Blazor Kanban

A concise Blazor sample demonstrating how to bind an observable data collection to the [Blazor Kanban](https://www.syncfusion.com/gantt-sdk/blazor-kanban-board) component. The sample shows how the Kanban board automatically reflects additions, deletions, and updates when using an observable collection as the data source.

## Overview

Use this project to learn how to integrate `ObservableCollection<T>` (or similar observable patterns) with the Blazor Kanban component so UI updates occur automatically when the collection changes. This is useful for real-time updates or local in-memory editing scenarios.

## Features

- Automatic UI updates when the data collection changes
- Examples for add, update, and delete operations bound to the Kanban board
- Pattern for integrating observable collections with Blazor and Syncfusion components

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`BindObservableDataCollection.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `BindObservableDataCollection.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation**: https://help.syncfusion.com/gantt-sdk/blazor/kanban/data-binding#binding-with-observable-collection

**Online example**: https://blazor.syncfusion.com/demos/kanban/observable?theme=fluent2

## Troubleshooting & support

If you encounter issues, confirm that packages are restored, the project builds, and the license key is registered correctly. For more details about Syncfusion components consult the Syncfusion Blazor documentation.
