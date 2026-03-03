```mermaid
%%{init: {"theme": "default"}}%%
graph TD;
    A[Client] -->|HTTP Requests| B[Web Server];
    B --> C[Application Server];
    C -->|Database Queries| D[Database];
    C -->|Cache| E[Redis Cache];
    F[Payment Gateway] --> C;
    C -->|User Management| G[User Accounts];
    C -->|Product Management| H[Products];
    C -->|Order Management| I[Orders];
    style A fill:#f9f,stroke:#333,stroke-width:4px;
    style B fill:#ccf,stroke:#333,stroke-width:4px;
    style C fill:#cfc,stroke:#333,stroke-width:4px;
    style D fill:#ff9,stroke:#333,stroke-width:4px;
    style E fill:#fcc,stroke:#333,stroke-width:4px;
    style F fill:#ccf,stroke:#333,stroke-width:4px;
    style G fill:#dfd,stroke:#333,stroke-width:4px;
    style H fill:#dfd,stroke:#333,stroke-width:4px;
    style I fill:#dfd,stroke:#333,stroke-width:4px;
```