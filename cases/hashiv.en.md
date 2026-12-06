# Hashiv — business accounting for Armenia

[All projects](../README.en.md) · [Русский](hashiv.md)

A web application for small businesses: deals, business partners, document workflows, and accounting. The interface is available in Russian, English, and Armenian.

**Technologies:** TypeScript, React, Node.js, SQLite, Docker, GitLab CI, Kubernetes.

## My role

Project development and application delivery. One completed stage was setting up a separate cloud development environment while preserving the running application and its existing automated deployment.

## Key decisions

- A reproducible development environment with a pinned Node.js version.
- Separate test data and local email handling.
- A private preview for working on the interface.
- CI checks and builds; application delivery through GitLab and GitOps to Kubernetes.

## Results

During validation on December 6, 2026, the development environment started successfully, and type checking, tests, and the build passed. The private preview worked in the browser. The running application remained available, with its delivery configuration unchanged.
