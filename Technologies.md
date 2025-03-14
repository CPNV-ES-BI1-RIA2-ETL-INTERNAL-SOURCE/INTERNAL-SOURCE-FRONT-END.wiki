# Technologies used for this project
## Angular 
The project is developed using [Angular](https://angular.dev/) with [JavaScript](https://developer.mozilla.org/fr/docs/Web/JavaScript).

We needed a widely adopted frontend framework that provides strong tooling, a structured development environment, and seamless support for building rich internet applications (RIA). 

The framework had to meet the following constraints:
* Modular architecture supporting components, services, and dependency injection
* Client-side rendering (CSR) with efficient state management and caching
* Native support for event handling, routing, and form validation
* Optimized performance through lazy loading and efficient change detection
* Built-in support for testing with end-to-end and unit tests

We also considered React, Next.js, and Vue, but they primarily focus on Server-Side Rendering (SSR), which was not our requirement. While Next.js allows CSR, additional configuration is needed for caching and state management. Angular was chosen because it provides all the necessary tools out of the box, ensuring a structured and scalable solution.

This [site](https://dev.to/hitesh_developer/angular-vs-nextjs-a-detailed-comparison-34ki?utm_source=chatgpt.com) describe the main diffrences between Angular and Next.js.

### Javascript 
We chose [JavaScript](https://developer.mozilla.org/fr/docs/Web/JavaScript) because it is the most widely supported and recognized language for web development. As the default language of the web, it ensures maximum compatibility across browsers and devices without requiring additional compilation or transpilation.

This [site](https://www.geeksforgeeks.org/difference-between-typescript-and-javascript/) describe the main diffrences between TypeScript and JavaScript.

## PlantUML
We chose [PlantUML](https://plantuml.com/guide) for all our UML diagrams because it allows us to create high-quality, text-based UML diagrams quickly and in a version-controlled manner. Unlike traditional UML tools like Astah, which store diagrams in binary files, PlantUML enables diagrams-as-code, making it easy to track changes in Git and collaborate efficiently.

## Keycloak-angular
We chose [keycloak-angular](https://www.npmjs.com/package/keycloak-angular) to integrate our Angular application with Keycloak for authentication. The library was selected primarily for these essential features:

* Easy initialization through Angular's dependency injection
* Simplified login/logout flows through a clean API
* Easy access to user profile information

As a beneficial addition, it also provides route protection through guards that can restrict access based on authentication state or user roles.

This focused solution allows us to implement secure authentication with minimal configuration while avoiding the complexity of manually implementing OAuth 2.0/OpenID Connect protocols.

