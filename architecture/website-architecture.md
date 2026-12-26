# Website Architecture

This conceptual functional architecture reflects the developer-confirmed scope and supplied public technology observations. It is not a verified infrastructure or database diagram.

```mermaid
flowchart TD
    U["Visitor or member"] --> F["WordPress website / Elementor presentation"]
    F --> W["WordPress CMS"]
    W --> L["LearnDash LMS"]
    W --> M["Membership and subscription functionality"]
    M --> P["Payment integration"]
    M -. "Conceptual access relationship" .-> L
    W --> D["MySQL content and application data"]
    A["Authorized site administrator"] --> W
    F -.-> T["Publicly detected analytics and supporting tools"]
```

## Functional Layers

- **Presentation:** public pages, navigation and learning entry points.
- **CMS:** management of website content and WordPress functionality.
- **Learning:** LearnDash course content and associated learning access.
- **Membership and subscriptions:** membership-related and subscription-related functionality.
- **Payment integration:** connection to payment processing; provider and transaction details are undisclosed.
- **Data:** WordPress/MySQL foundation; actual schemas and deployment topology are not documented.

Arrows illustrate functional relationships only; they do not establish integration endpoints, storage of payment information or production access-control behavior.

[Return to project overview](../README.md)
