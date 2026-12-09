# Changelog

## Unreleased

### Changed (security)
- Messaging: `<OASISMessaging>`, `<OASISChatWidget>` and `useOASISMessaging` now create their engine with end-to-end
  encryption `'required'` by default (before, they used the engine default, plain text). A message to a recipient who
  has not published a device key is not sent: it is marked failed with an error. Opt out explicitly with the new
  `encryption` prop: `'whenAvailable'`, or `'off'` (local tests only). An unknown value throws instead of falling back
  to a weaker mode. `messagingEncryption()` and the `OASISMessagingEncryption` type are exported.
- The `@oasisomniverse/web4-api` peer range is now `>=2.2.0`, the first published version with the `encryption` option.

### Fixed
- The empty messaging state now includes `authRequired: false`, which `MessagingState` requires since web4-api 2.2.0.

### Added
- Unit tests for the messaging components: `npm test` (vitest and jsdom).
