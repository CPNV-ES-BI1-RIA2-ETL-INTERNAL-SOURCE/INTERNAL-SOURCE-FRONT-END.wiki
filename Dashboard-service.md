# Dashboard Service

## Overview

The Dashboard Service is responsible for fetching QuickSight dashboard URLs from a Lambda API. It provides a simple interface for components to retrieve dashboard URLs and handles error cases appropriately.

## Components

### Dashboard Interface

A simple interface that represents the response structure containing an array of QuickSight dashboard URLs.

### Dashboard Service

A service that handles the communication with the Lambda API to fetch dashboard URLs. It includes:

- HTTP POST request to Lambda API
- Error handling with custom exceptions
- Observable-based response handling

### Dashboard Exception

A custom exception class that wraps HTTP errors with:

- Descriptive error messages
- Original error preservation for debugging

## Configuration

### Environment Variables

Required configuration:

- `lambdaUrl`: Lambda API endpoint URL
- `identityType`: Request identity type

## Testing

The service includes unit tests for:

- Successful URL retrieval
- Error handling scenarios

## Usage

Components can inject and use the service to fetch dashboard URLs:

```typescript
import { Component, inject } from "@angular/core";
import { DashboardService } from "./dashboard.service";

@Component({
  selector: "app-dashboard",
  template: "@for (url of dashboardUrls; track url) { {{ url }} }",
})
export class DashboardComponent {
  dashboardService = inject(DashboardService);
  dashboardUrls: string[] = [];

  ngOnInit() {
    this.dashboardService.getDashboard().subscribe({
      next: (dashboard) => (this.dashboardUrls = dashboard.urls),
      error: (error) => console.error(error),
    });
  }
}
```