# Interview Prep Doc

### 1. Why did you choose a monorepo architecture for your Graph RAG platform?

I chose a monorepo because the frontend, backend and retrieval engine are closely related during development. It allows me to maintain API contracts, documentation and implementation changes within a single commit. I still maintain clear boundaries between components so they can be independently tested and deployed as the application grows.