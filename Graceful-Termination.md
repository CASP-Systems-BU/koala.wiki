
## TL;DR

We do not support fault tolerance or graceful termination for now. This page documents the cluster shut down behavior.

## How to shut down the system

We manually kill the Coordinator process. Since the Coordinator maintains control plane gRPC connection with each worker, the connection failure will shut down all worker processes automatically. Currently, there is no graceful termination handling for both Coordinator and Workers.

**Pebble state flush**: we do not explicitly flush or graceful terminates the pebble instance upon worker termination, so the state durability relies on the WAL. By default, WAL is disabled, we should enable it if we want to keep state across runs e.g. use a warm-up phase to accumulate state.