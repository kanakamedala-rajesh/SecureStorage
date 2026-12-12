# SecureStorage

## Follow the storage contract

This offline C++11 library targets Linux and Android. Begin with [SecureStorageManager](src/SecureStorageManager.h) and its callers. Follow persistence through `src/storage`, key derivation and authenticated encryption through `src/crypto`, and external file events through `src/file_watcher`.

- Preserve the public API, `Error::Errc` outcomes and readability of existing data. Flag an incompatible format change before replacing the format.
- Use disposable directories, synthetic serial numbers and generated test data. Keep plaintext, keys and device identifiers out of logs and reports.
- For write or recovery changes, exercise the manager after reopening the store. Check a normal round trip, a damaged primary with a valid backup and a case with no trustworthy copy. Verify the returned error and the data left on disk. Reject unauthenticated data.
- When an observation conflicts with the documentation, reproduce it on the current revision and explain which behavior the test established.

## Verify the affected target

For a Linux build, run these commands from the repository root. CMake uses FetchContent for Mbed TLS and GoogleTest, so a fresh build requires available sources.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
(cd build/tests && ctest -N && ctest --output-on-failure)
```

Testing is enabled in [tests/CMakeLists.txt](tests/CMakeLists.txt). Confirm that CTest lists and runs the expected suites. An empty run provides no test evidence.

Use the ABI and API combinations in [CI](.github/workflows/ci.yml) for Android changes. If an NDK or device is unavailable, finish independent host checks and report which target remains unverified. Record cross-compilation and device execution separately.
