# Reasons for Not Using SSO Example Apps

Our team has developed custom npm packages for integrating with the Single Sign-On (SSO) service in our React/Express applications, and decided not to use the provided example apps for the following reasons:

## Use of Environment Variables in Frontend
- **Exposure to Browser**: We avoid using environment variables in our frontend applications to prevent exposing configuration details to the client-side.
- **DevOps Complexity**: Integrating environment variables adds complexity for our DevOps team, which we prefer to avoid.
- **Alternative Configuration**: Instead of using environment variables, we can securely provide configuration variables through an API endpoint if necessary.

## Standardization and Ease of Integration
- **Consistent SSO Integration**: Our packages ensure a standardized way of integrating with SSO across all applications, simplifying onboarding and troubleshooting for developers.
- **Simplified Authentication Setup**: Our packages reduce the time and effort required to set up authentication, offering a straightforward installation process compared to manual copying and pasting from example apps.
- **Boilerplate Reduction**: Our packages abstract away repetitive boilerplate code needed for SSO integration, making our codebase cleaner and more maintainable.

## Control and Customization
- **Centralized Authentication Control**: Our packages allow us to centrally manage how authentication is implemented across all projects within IMB.
- **Reduced External Dependencies**: We aim to minimize reliance on external packages. Our solution allows for quicker fixes and customizations, unlike example apps that depend on libraries like passport, session, or keycloak adapters.

## Enhanced Features
- Our packages provide additional functionalities not available or explicitly mentioned in the example apps, including:

    ### React Package Features
    - Customizable login and logout functions with parameters like identity provider hints.
    - A utility function to check user roles.
    - A convenient user data object and a normalized schema for data from different identity providers.
    - Simplified methods for calling protected endpoints and integrating proxy passes.
    - TypeScript types support.
    - Automatic token refresh and a popup for re-login upon token expiration.

    ### Express Package Features
    - Straightforward integration with Express applications.
    - Additional options for events post-login and logout.
    - Easy ways to protect routes behind authentication and authorization.
    - A utility function to check user roles.
    - A convenient user data object and a normalized schema for data from different identity providers.
    - TypeScript types support.

These considerations led us to develop and utilize our custom npm packages for SSO integration in our React/Express applications, ensuring a more secure, standardized, and feature-rich implementation.
