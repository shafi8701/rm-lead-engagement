# pipelines

Build and deployment pipelines (CodePipeline or the bank's CI/CD).

Every build: unit tests, contract tests, dependency scanning, code scanning, secret detection, container image scanning.

Releases: per-service canary (20% -> 40% -> 100%) using load-balancer weighted target groups; promotion through dev -> qa -> uat -> prod.
