Build the Visual Studio port solution with build_port from the checkout.
The wrapper forwards to application_build_helper --build-port.

The helper reads origin, removes .git, and splits <operating_system>-<name>.
For origin github.com/ca2/windows-main it builds solution-windows/main_port.sln.
The old main-port.sln was renamed to main_port.sln. Windows is currently the
supported solution host. The native host architecture selects x64, Win32 or ARM64;
--architecture=<platform> overrides it. --plan prints the selection and commands.

Release, Debug, StaticRelease and StaticDebug run in that order. MSBuild uses
available process-affinity processors for /m, with CL_MPCount=1 to avoid multiplying
compiler processes across projects. Configurations run sequentially. Failures are
reported per configuration and the command returns nonzero if any failed.
MSBUILD_EXE_PATH selects an explicit MSBuild; otherwise vswhere finds the installed
Visual Studio MSBuild. No compiler from an unrelated PATH installation is selected.

Every first-party wrapper imports operating_system-windows/PortStorage.targets
last. It routes DLLs and executables to the sibling
operating_system/storage-windows/<architecture>/<configuration>/third/binary,
and import/static libraries to the corresponding third/library directory.
Normal MSBuild wrappers use TargetName for filenames and report missing outputs
after Build. Makefile wrappers such as KTX retain their own matching staging logic.
StoragePortImportLibrary isolates the existing helper dependency-staging mode;
that mode is deliberately not overridden by the normal storage output adapter.

ReportPortStorage is an evaluation-only MSBuild target for auditing a wrapper's
output paths. All 26 wrappers were checked for the four x64 configurations.
Native tests built a small fixture and bzip2 across all four configurations.
The full x64 Debug port solution also built successfully after removal of the
obsolete JPEG application-output copy step. The full four-configuration solution
matrix was not repeated as part of that verification.
ARM64 and ReactOS runtime behavior was not tested; upstream restrictions still
apply (for example, KTX rejects Win32).
Port wrapper builds must not copy SDK outputs into legacy application folders
such as cmake-build-debug/output. Consumers stage runtime files separately; port
projects publish their outputs into the storage profile.
