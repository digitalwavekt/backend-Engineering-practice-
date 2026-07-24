Built a static website hosted on AWS S3 and distributed globally using Amazon CloudFront CDN with cache analysis, latency comparison, and invalidation.
arcti for this - 
                 User
                   │
                   ▼
          Browser (Chrome)
                   │
                   ▼
               DNS Lookup
                   │
                   ▼
          CloudFront Domain
                   │
                   ▼
        Nearest Edge Location
          (Mumbai/Singapore)
                   │
        ┌──────────┴──────────┐
        │                     │
   Cache Hit             Cache Miss
        │                     │
        ▼                     ▼
     HTML File          S3 Bucket
                              │
                              ▼
                        index.html