# How to load appointments on demand in Blazor Scheduler

This quick start project demonstrates how to efficiently load appointments on demand in the [Blazor Scheduler](https://www.syncfusion.com/scheduler-sdk/blazor-scheduler), fetching data asynchronously instead of loading all records upfront to improve performance. It showcases integrating the scheduler with a SQL Server database using Entity Framework Core, handling CRUD operations with load-on-demand functionality, and reducing initial load time and network overhead for scalable scheduling applications.

## Features

- **On-demand appointment loading** - Demonstrates how to load Scheduler appointments dynamically based on the currently visible date range.
- **Optimized data retrieval** - Fetches only the required appointment data instead of loading the entire dataset at once.
- **Improved performance** - Reduces initial load time and enhances Scheduler responsiveness when working with large datasets.
- **Dynamic date range requests** - Retrieves event data automatically as users navigate between days, weeks, months, or custom views.
- **Efficient memory utilization** - Minimizes client-side memory consumption by loading only relevant scheduling records.
- **Remote data integration** - Connects the Scheduler to server-side APIs for on-demand appointment retrieval.
- **Scalable scheduling solution** - Supports enterprise applications with thousands of appointments across multiple resources and date ranges.
- **Seamless user experience** - Ensures smooth navigation and interaction while loading data in the background.
- **Syncfusion Scheduler integration** - Showcases on-demand data loading capabilities available in the Syncfusion Blazor Scheduler component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`SchedulerLoadOnDemand.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the (`SchedulerLoadOnDemand.csproj`) file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```


* Apply database migrations using the terminal:
   ```
   dotnet ef database update
   ```
   This will create the database based on the application models. Ensure that the required EF Core packages are properly installed.

Open the URL displayed in the terminal after the application starts.

## Documentation

For more information, refer to the following Syncfusion Blazor documentation:

* **Introduction**: https://blazor.syncfusion.com/documentation/introduction
* **Schedule Component**: https://help.syncfusion.com/scheduler-sdk/blazor/schedule/getting-started-with-server-app
* **Load on Demand**: https://help.syncfusion.com/scheduler-sdk/blazor/schedule/data-binding#load-on-demand

## Support

If you have any questions or need assistance, please refer to the official Syncfusion support channel or documentation.
