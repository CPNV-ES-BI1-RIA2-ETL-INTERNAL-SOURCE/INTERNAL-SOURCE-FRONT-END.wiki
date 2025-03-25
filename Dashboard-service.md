# Dashboard Service

## Overview

The Dashboard Service is responsible for fetching QuickSight dashboard URLs from a Lambda API. It provides a simple interface for components to retrieve dashboard URLs and handles error cases appropriately. The service implements caching to optimize performance and reduce API calls.

## Components

### Dashboard Interface

A simple interface that represents the response structure containing an array of QuickSight dashboard URLs.

### Dashboard Service

A service that handles the communication with the Lambda API to fetch dashboard URLs. It includes:

- HTTP POST request to Lambda API
- Error handling with custom exceptions
- Observable-based response handling
- Integration with Cache Service for data persistence

### Cache Service

A generic caching service that provides:

- LocalStorage-based persistence
- Type-safe caching with TypeScript generics
- Configurable TTL (Time To Live)
- Automatic cache invalidation
- Cache key prefixing for namespace isolation

### Dashboard Exception

A custom exception class that wraps HTTP errors with:

- Descriptive error messages
- Original error preservation for debugging

## Configuration

### Environment Variables

Required configuration:

- `lambdaUrl`: Lambda API endpoint URL
- `identityType`: Request identity type
- `cache.defaultTTL`: Default cache duration (5 minutes)
- `cache.keys.dashboard`: Cache key for dashboard data

## Testing

The service includes unit tests for:

- Successful URL retrieval
- Error handling scenarios
- Cache validation
- Cache hit/miss scenarios
- Cache expiration
- Cache clearing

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

  // Force refresh by clearing cache
  refreshDashboard() {
    this.dashboardService.clearCache();
    this.loadDashboard();
  }

  private loadDashboard() {
    this.dashboardService.getDashboard().subscribe({
      next: (dashboard) => (this.dashboardUrls = dashboard.urls),
      error: (error) => console.error(error),
    });
  }
}
```

## Caching System

The service implements a robust caching mechanism that:

### Storage

- Uses LocalStorage for persistent caching
- Implements namespace isolation with key prefixing
- Handles JSON serialization/deserialization automatically

### Features

- Configurable TTL (Time To Live) per cache item
- Automatic cache invalidation on expiration
- Type-safe caching with TypeScript generics
- Cache clearing functionality
- Cache status checking

### Cache Flow

1. First request:

   - Checks cache (miss)
   - Fetches from API
   - Stores in cache
   - Returns data

2. Subsequent requests:

   - Checks cache (hit)
   - Returns cached data if not expired
   - Fetches from API if expired

3. Cache invalidation:
   - Automatic on TTL expiration
   - Manual via clearCache()
   - Per-key removal support

### Performance Benefits

- Reduces unnecessary API calls
- Improves application responsiveness
- Persists data across page refreshes
- Reduces server load

## Dependencies

- Angular HttpClient
- RxJS
- Environment configuration
- LocalStorage API
