# Intro
This functionality allows users to function as a partner account and create sub-organizations within the Traq system. This feature facilitates seamless collaboration between B2B customers, enabling Traq users to manage consents in a multi-level structure with multiple clients in an organized manner.

# Prerequisites

Partner organization in Traq is identified by field partner equal to true. [Traq admin does this]
Super controller in a partner account is needed for creating sub organizations. Traq creates this by internal script org.find_or_create_super_controller! [Traq admin does this]
Partner organizations must have at least 1 consent declaration, marked as "Use as template if sub-organizations are created." (declaration_template: true/false). This flag has to be set currently by a Traq-admin developer. This attribute will most likely be made available in the front-end for an upcoming release 2023/2024.
