## Authentication Architecture

We implemented a provider-based authentication architecture that abstracts Keycloak integration through a clean interface. This approach offers several advantages:

### Provider-Based Architecture

Rather than directly integrating with Keycloak-angular, we designed a provider interface that:

- Decouples the application from specific authentication providers
- Enables easy switching between different auth providers if needed
- Standardizes authentication operations through a consistent interface
- Simplifies testing through mock providers

The `AuthService` acts as a facade, delegating to the configured provider (currently `KeycloakProvider`), which handles the actual Keycloak integration. This extra abstraction layer gives us flexibility while maintaining a clean API for authentication.

### Keycloak Setup

To use this authentication system with Keycloak:

#### Prerequisites

- Docker engine installed

#### Start Keycloak

Run the following command to start Keycloak with Docker:

```bash
docker run -p 8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.1.3 start-dev
```

This command:

- Exposes Keycloak on port 8080
- Creates an initial admin user with username `admin` and password `admin`

#### Configure Keycloak

After starting Keycloak, follow these steps to configure it for use with the application:

1. **Access the Admin Console**

   - Open http://localhost:8080 in your browser
   - Log in with username `admin` and password `admin`

2. **Create a New Realm**

   - Click on the dropdown in the top-left corner (shows "master" by default)
   - Click "Create Realm"
   - Enter a name for your realm (e.g., "ria-realm")
   - Click "Create"

3. **Create a Client**

   - In your new realm, go to "Clients" in the left sidebar
   - Click "Create client"
   - Set "Client type" to "OpenID Connect"
   - Set "Client ID" to `angular-client`
   - Click "Next"
   - Ensure "Standard flow" is enabled
   - Click "Next"
   - Under "Login settings":
     - Set "Valid redirect URIs" to `http://localhost:4200/*`
     - Set "Web origins" to `http://localhost:4200`
   - Click "Save"

4. **Create a User**
   - Go to "Users" in the left sidebar
   - Click "Add user"
   - Fill in the following fields:
     - Username: choose a username
     - Email: enter a valid email
     - First Name and Last Name (optional)
   - Click "Create"
   - Go to the "Credentials" tab
   - Set a password and toggle "Temporary" to "Off"
   - Click "Set Password"

### Integrating with the Frontend

Once Keycloak is set up, you can configure your Angular application to use it for authentication. The application is already configured to use Keycloak, but you may need to adjust settings in the environment files to match your Keycloak setup.

   ```typescript
   auth: {
     provider: 'keycloak',
     config: {
       url: 'http://localhost:8080',
       realm: 'ria-realm',
       clientId: 'angular-client'
     }
   }
   ```