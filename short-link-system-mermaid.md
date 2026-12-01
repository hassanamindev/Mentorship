# Short Link System Flow

## 1. System architecture

```mermaid
flowchart TD
    Client --> LoadBalancer[Load Balancer]
    LoadBalancer --> ServerA[Server]
    LoadBalancer --> ServerB[Server]
    LoadBalancer --> ServerC[Server]
    ServerC --> ShorterLinkWebsite[Shorter Link Website]
    ShorterLinkWebsite --> User
```

## 2. Write flow

```mermaid
flowchart TD
    User --> Write
    Write --> SubmitLongLink[User Put a Long Link]
    SubmitLongLink --> Validation
    Validation --> GenerateCode[Make a Unique Short code]
    GenerateCode --> StoreDatabase[Store in Database]
```

## 3. Read flow

```mermaid
flowchart TD
    User --> Read
    Read --> OpenOriginal[Request from user to open the Original Link]
    OpenOriginal --> Cache

    Cache -->|Cache Miss| CacheMiss
    CacheMiss --> CheckDatabase[Check in Database]
    CheckDatabase --> GetCacheResult[Get a Result in Cache]
    GetCacheResult --> RedirectMiss[Redirect to The Original link]
    RedirectMiss --> OriginalResponseMiss[The Original link response User]
    OriginalResponseMiss --> UpdateReportMiss[Update Report for User's Short code]

    Cache -->|Cache Hit| CacheHit
    CacheHit --> RedirectHit[Redirect to The Original link]
    RedirectHit --> OriginalResponseHit[The Original link response User]
    OriginalResponseHit --> UpdateReportHit[Update Report for User's Short code]
```

## 4. User-facing components

```mermaid
flowchart LR
    ShorterLinkWebsite[Shorter Link Website] --> User
    User --> Reports
    User --> Dashboard
```
