---
'@nicknisi/pi-adr': patch
---

Read `adr.dir` when the prompt is built instead of at extension load. pi exposes action methods as throwing stubs until the extension runtime binds, so calling `getSettings()` during load aborted the whole extension with "Extension runtime not initialized"; the setting still applies to every prompt.
