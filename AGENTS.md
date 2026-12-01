# Port wrapper builds

- Keep build/output adaptation in first-party wrapper projects and shared property
  sheets, outside vendored upstream source trees.
- Import operating_system/operating_system-windows/PortStorage.targets after the
  wrapper's Microsoft.Cpp.targets import. Normal DLL/executable outputs belong in
  storage-windows/<architecture>/<configuration>/third/binary; import and static
  libraries belong in third/library.
- Preserve the StoragePortImportLibrary isolated dependency-staging mode.
- Keep solution configuration mappings aligned with the same project configuration
  and architecture; do not map StaticDebug or StaticRelease to shared Release.
- Audit changed output settings with ReportPortStorage and verify representative
  native DLL and static-library builds. State which architectures/toolchains ran.
