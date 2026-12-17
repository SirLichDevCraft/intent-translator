# Security and privacy

For “make it secure”, define the asset, the actors, and the action each actor may perform. Trace where untrusted input enters, where identity is established, where permission is decided, and which data leaves the system. Prioritize plausible failures by consequence and exposure. Use project-approved controls and existing platform facilities.
Match controls to decisions
- Private by default. Collect only data required for the feature. Check response fields, analytics, crash reports, local caches, backups, and retention. A hidden field in a UI can still be exposed in its payload. Prefer explicit response models and synthetic test fixtures.
- Only owners can edit. Verify identity and scope the resource lookup to the permitted actor or tenant on the trusted side. Enforce the same rule for reads, writes, exports, background jobs, and cached results. Recheck permissions when long-lived work executes if access can change.
- Reliable sign-in. Use maintained identity libraries. Review session lifetime, revocation, logout, account recovery, and storage appropriate to the platform. For cookie-authenticated writes use suitable cross-site request protections. Keep credentials and privileged service keys out of shipped clients and logs.
- Safe data handling. Validate input type, bounds, and business rules at the receiving boundary. Use parameterized queries and context-appropriate output encoding. Set resource limits for uploads and expensive processing. Avoid returning internal error details to clients.
- Fair multiplayer. Keep consequential inventory, rewards, and match outcomes under authoritative control. Validate allowed transitions against current state. Reconcile predicted presentation with confirmed results. Avoid giving each client private state belonging to other players.
Verify with isolated fixtures
Create a small permission matrix in local tests covering an owner, a different user, an unauthenticated caller, and a revoked role. For each affected action check allowed behavior and denied behavior. Verify the resulting stored state and absence of private fields in responses or logs. Check that cached content cannot appear after switching accounts. Use dummy secrets and disposable data.

Report the boundary covered, the tests actually run, and any unresolved configuration or operational dependency. Passing a local permission test supports a specific claim. It cannot establish production configuration, legal compliance, or overall security. Mention separate review needs only when relevant to the requested scope.
Decision example
If a shared tablet shows the previous account’s orders on sign-in, inspect cache keys and outstanding requests. Scope entries to the active account, clear private state on logout, and verify that late responses cannot repopulate the previous view.


