This document outlines our implementations for managing advanced routing within Symfony, specifically using PHP configurations, attributes, and dependency injection.

The routing system handles complex application logic including dynamic checks, explicit configuration, URL generation, and prefixing.

## Dynamic Route Checking

The `App\Routing\RouteChecker` class (tagged as a `#[AsRoutingConditionService]`) contains logic to evaluate routing conditions dynamically.

In `config/routes.php`, route4 incorporates this via the condition property: `service('route_checker').check(request)`.

Note: For testing purposes, `RouteChecker` randomly forces a 404 "No route found" behavior on 70% of requests to simulate failure behaviors.

## Configuration via PHP and Attributes

Routing is explicitly defined in `config/routes.php` and natively within Controllers.

* PHP Configs (`routes.php`): 

Handles static routes (e.g., rendering `route8.twig.html` natively bypassing the controller altogether), redirection (`route9`), default values, UUID parsing, and localized parameters.

* Controller Attributes (`RouteController.php`): 

Attributes define localized requirements like `_locale` and `_format`. The `__invoke` fallback behavior automatically redirects users between endpoints randomly when no explicit action is matched.

* Bulk Imports (`attributes.php`): 

Demonstrates how entire controllers are imported using attribute prefixes (e.g., appending `/route_testing` or `route_testing_`).

## URL Generation

In Controllers: Utilizing the `$this->generateUrl()` method in `RouteController`.

In Services: `RouteService.php` explicitly injects `UrlGeneratorInterface` to generate contextually aware, relative, or absolute paths without needing the router container overhead.

