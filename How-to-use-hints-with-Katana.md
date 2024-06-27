1. Clone the `hints` branch of the repository:
    * `git clone -b hints https://github.com/reilabs/dojo.git; cd dojo`
2. Start the hints server:
    * `cd examples/vrf-oracle/hints-support`
    * `cargo run`
    * Make sure hints server is running on the port :3000
3. Run tests (make sure the hints server is running in a separate tab):
    * `CAIRO_ORACLE_SERVER="http://0.0.0.0:3000" CAIRO_ORACLE_CONFIG="$PATH-TO-DOJO/examples/vrf-oracle/hints-support/Oracle.lock" cargo run -p sozo -- --manifest-path ./examples/vrf-oracle/Scarb.toml test`
4. Run the sequencer (make sure the hints server is running in a separate tab):
    * `CAIRO_ORACLE_SERVER="http://0.0.0.0:3000" CAIRO_ORACLE_CONFIG="$PATH-TO-DOJO/examples/vrf-oracle/hints-support/Oracle.lock" cargo run -p katana -- --disable-fee`
5. Deploy a sample project to the sequencer (make sure the hints server and katana are running):
    * `cargo run -p sozo -- --manifest-path ./examples/vrf-oracle/Scarb.toml build`
    * `cargo run -p sozo -- --manifest-path ./examples/vrf-oracle/Scarb.toml migrate apply`
    * `cargo run -p sozo -- --manifest-path ./examples/vrf-oracle/Scarb.toml execute 0x5c70a663d6b48d8e4c6aaa9572e3735a732ac3765700d470463e670587852af spawn`

## Defining custom hints
Use `scarb hints-generate` from the cairo-hints project to generate the `Oracle.lock` file with hint definitions.