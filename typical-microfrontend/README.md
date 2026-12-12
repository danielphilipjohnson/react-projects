# Microfrontend Study: Vite Module Federation

A host and remote React app sharing components and state at runtime with Module Federation, built to understand runtime sharing versus build-time library sharing.

## Architecture

- `host/` the shell app. Consumes the remote at runtime from `remoteEntry.js`, shares React and ReactDOM
- `remote/` the remote app. Exposes `./Button` and `./store`, shares React, ReactDOM and Jotai
- Shared Jotai store means state crosses the federation boundary, not just components

## Key idea

An app split is runtime sharing: the home page header can expose components to a detail page without republishing a library. A library is build-time sharing: consumers only get updates on reinstall. Microfrontends trade deployment independence for runtime coupling, and this study makes that trade concrete.

## Run it

```bash
# terminal 1, remote on port 5001
cd remote && pnpm install && pnpm build && pnpm preview --port 5001

# terminal 2, host
cd host && pnpm install && pnpm dev
```

## Status

Learning study from 2023, brought up to spec as part of a repo upgrade programme. Next steps: TypeScript conversion, deployed demo, notes on failure modes when the remote is down.

## About the author

Daniel Philip Johnson, senior frontend engineer moving into AI engineering, based in Truro, Cornwall, UK.
[GitHub profile](https://github.com/danielphilipjohnson) · [Website](https://danielphilipjohnson.com)
