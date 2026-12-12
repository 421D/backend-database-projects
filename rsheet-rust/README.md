# RSheet — Concurrent Spreadsheet Server

RSheet is a concurrent spreadsheet server implemented in Rust. Multiple clients can read and update cells while expressions and dependent cells are recalculated in the background.

The expression parser and connection abstractions are provided by the rsheet_lib crate. The server implementation manages shared spreadsheet state, cell dependencies, concurrent client connections and recalculation.

## Capabilities

- Set and read spreadsheet cells with commands such as set A1 5 and get A1.
- Evaluate expressions that reference individual cells, one-dimensional ranges and two-dimensional ranges.
- Recalculate dependent cells after an upstream cell changes.
- Propagate errors through dependent cells.
- Handle multiple client connections concurrently.

## Implementation flow

### 1. Accept client connections

The server supports a terminal connection manager and socket connections. Each accepted connection is handled on its own thread, while clients share a common spreadsheet state.

### 2. Process cell updates

When the server receives a set command, it parses the expression and identifies the referenced cells. It replaces that cell's previous dependency links, increments its version and sends the update to a background worker.

### 3. Evaluate expressions and update dependents

A worker builds an evaluation environment from current cell values and evaluates the changed expression. It writes the result only if the cell version is still the one captured when evaluation began. This prevents an older calculation from overwriting a newer update.

After updating a cell, the worker finds cells that depend on it and recalculates them in turn. Downstream dependents are refreshed through the same update flow.

### 4. Maintain dependency relationships

The server tracks both the cells referenced by each expression and the cells that depend on a given cell. When an expression changes, its old links are removed before the new links are recorded.

### 5. Keep reads consistent

For a get command, the server captures the latest issued update sequence and waits until background processing has completed through that point. It then returns the cell value or its error state.

## Shared state and synchronization

The shared state stores cell values and expressions, per-cell versions, error states, and forward and reverse dependency relationships. Synchronization uses Rust primitives including Arc, Mutex, Condvar and mpsc.

## Implementation scope

The implementation covers server-side state management, per-connection handling, dependency graph updates, asynchronous recalculation, stale-result protection and coordination between updates and reads.

This repository keeps the project description and implementation flow; it does not include the source files.