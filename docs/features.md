# Technical Specifications & Data Privacy — RevLatch by JE Horizon

## Architectural Principles

1. **Local-First Execution:** All business logic, calculation engines, and file operations execute directly on the local machine.
2. **Zero Telemetry:** The application does not include third-party tracking pixels, behavioural analytics, or background telemetry beacons.
3. **Storage Isolation:** Application data is stored in the user's isolated local app directory using secure local storage (SQLite with atomic write transactions, Windows DPAPI encryption).
4. **Resilient Offline Operation:** Full functionality remains accessible without an active internet connection.

## Key Feature Matrix

### Visual overlay and difference detection between PDF drawing revisions.

Operates entirely within local process memory and writes directly to local storage.
### Automated sheet match suggestions with manual confirmation controls.

Operates entirely within local process memory and writes directly to local storage.
### Markup tools for highlighting modifications and documenting significance notes.

Operates entirely within local process memory and writes directly to local storage.
### Content-fingerprinted decision ledgers that prevent review-state loss.

Operates entirely within local process memory and writes directly to local storage.
### Exportable review packets for team and client handoffs.

Operates entirely within local process memory and writes directly to local storage.


## Security & Integrity

- **Database Engine:** Embedded SQLite with Write-Ahead Logging (WAL) and foreign-key constraints.
- **Data Boundaries:** Zero customer data is uploaded to remote servers during regular usage.
