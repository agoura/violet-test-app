# violet-test-app (lbtest)

A trivial VioletOS open app used purely as a test fixture for the
LaunchBay Violet emulator scenarios: it displays its version and writes a
marker to its own `/data`, so install / update (with data preserved) /
downgrade-refused / remove flows can be proven end-to-end.

Releases v1.0.0 and v1.0.1 carry the `lbtest-aarch64.elf` assets the test
catalogs pin. This is a fixture, not a product app.
