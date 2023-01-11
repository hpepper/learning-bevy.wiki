# Bevy documentation

Coordinate system

See: https://bevy-cheatbook.github.io/features/coords.html

* 2D the 0,0 is a the center of the screen.

## Bevy project

Add Cargo.toml

```text
[profile.dev]
opt-level = 1

[profile.dev.package."*"]
opt-level = 3

[dependencies]
bevy = "0.9"
```

.cargo/config.toml

mkdir .cargo

```text
# See: https://doc.rust-lang.org/cargo/reference/config.html
[build]
target-dir = "/tmp/rust_build/pong_target"
```

## Resources

Resource: a shared global piece of data[EcsGuide](https://github.com/bevyengine/bevy/blob/v0.7.0/examples/ecs/ecs_guide.rs)

* https://bevyengine.org/learn/book/getting-started/resources/
* https://bevy-cheatbook.github.io/programming/res.html

Resources allow you to store a single global instance of some data type, independently of entities[BCheat](https://bevy-cheatbook.github.io/programming/res.html).
Use them for data that is truly global for your app, such as configuration / settings[BCheat](https://bevy-cheatbook.github.io/programming/res.html).

Resources are accessed in much the same way that we access components.

* app.insert_resource()

### Timers

* https://bevy-cheatbook.github.io/features/time.html

## WASM

* [Unofficial Bevy Cheat Book - WebAssembly](https://bevy-cheatbook.github.io/platforms/wasm.html)
* [wasm-bind source](https://rustwasm.github.io/wasm-bindgen/reference/cli.html)
* [wasm optimization(speed)](https://bevy-cheatbook.github.io/platforms/wasm/size-opt.html)
* [Bevy in the Browser!](https://deepstacker.com/2021-07-08-bevy-in-the-browser/)

1. sudo apt install binaryen
2. update the [Cargo.toml](https://bevy-cheatbook.github.io/platforms/wasm/panic-console.html)
3. rustup target install wasm32-unknown-unknown
4. cargo install -f wasm-bindgen-cli
5. cargo build --release --target wasm32-unknown-unknown --target-dir ~/wasm_target/
6. wasm-bindgen --out-dir ~/wasm_out/ --target web ~/wasm_target/wasm32-unknown-unknown/release/pong.wasm
7. mv ~/wasm_out/pong_bg.wasm ~/wasm_out/org_pong_bg.wasm
8. wasm-opt -O3 -o ~/wasm_out/pong_bg.wasm ~/wasm_out/org_pong_bg.wasm
9. cp index.html ~/wasm_out
10. cp bevy.ico ~/wasm_out
11. cd ~/wasm_out
12. python -m http.server

## XXX

* https://crates.io/crates/bevy_debug_text_overlay

## Recipes

### Resources - recipes

#### Access a resource inside a function

```rust

// A resource to use for increasing speed when x seconds have passed since last score.
struct TimeSinceLastScore {
    stopwatch_timer: Stopwatch,
}

...

fn check_for_collisions(
    mut _commands: Commands,
    mut score_time_elapsed: ResMut<TimeSinceLastScore>,
    time: Res<Time>,
) {
```

## Troubleshooting

#### cannot move out of dereference of `bevy::prelude::ResMut<'_, ControllerImage>`

```text
mut controller_image_texture: ResMut<ControllerImage>
Go to ResMut | ControllerImage

cannot move out of dereference of `bevy::prelude::ResMut<'_, ControllerImage>`
move occurs because value has type `bevy::prelude::Handle<bevy::prelude::Image>`, which does not implement the `Copy` traitrustcE0507
```


####

```
error: failed to run custom build command for `alsa-sys v0.3.1`

Caused by:
  process didn't exit successfully: `/tmp/rust_build/pong_target/debug/build/alsa-sys-f4a385cccda77bf2/build-script-build` (exit status: 101)
  --- stdout
  cargo:rerun-if-env-changed=ALSA_NO_PKG_CONFIG
  cargo:rerun-if-env-changed=PKG_CONFIG_x86_64-unknown-linux-gnu
  cargo:rerun-if-env-changed=PKG_CONFIG_x86_64_unknown_linux_gnu
  cargo:rerun-if-env-changed=HOST_PKG_CONFIG
  cargo:rerun-if-env-changed=PKG_CONFIG
  cargo:rerun-if-env-changed=ALSA_STATIC
  cargo:rerun-if-env-changed=ALSA_DYNAMIC
  cargo:rerun-if-env-changed=PKG_CONFIG_ALL_STATIC
  cargo:rerun-if-env-changed=PKG_CONFIG_ALL_DYNAMIC
  cargo:rerun-if-env-changed=PKG_CONFIG_PATH_x86_64-unknown-linux-gnu
  cargo:rerun-if-env-changed=PKG_CONFIG_PATH_x86_64_unknown_linux_gnu
  cargo:rerun-if-env-changed=HOST_PKG_CONFIG_PATH
  cargo:rerun-if-env-changed=PKG_CONFIG_PATH
  cargo:rerun-if-env-changed=PKG_CONFIG_LIBDIR_x86_64-unknown-linux-gnu
  cargo:rerun-if-env-changed=PKG_CONFIG_LIBDIR_x86_64_unknown_linux_gnu
  cargo:rerun-if-env-changed=HOST_PKG_CONFIG_LIBDIR
  cargo:rerun-if-env-changed=PKG_CONFIG_LIBDIR
  cargo:rerun-if-env-changed=PKG_CONFIG_SYSROOT_DIR_x86_64-unknown-linux-gnu
  cargo:rerun-if-env-changed=PKG_CONFIG_SYSROOT_DIR_x86_64_unknown_linux_gnu
  cargo:rerun-if-env-changed=HOST_PKG_CONFIG_SYSROOT_DIR
  cargo:rerun-if-env-changed=PKG_CONFIG_SYSROOT_DIR

  --- stderr
  thread 'main' panicked at 'Could not run `"pkg-config" "--libs" "--cflags" "alsa"`
  The pkg-config command could not be found.

  Most likely, you need to install a pkg-config package for your OS.
  Try `apt install pkg-config`, or `yum install pkg-config`,
  or `pkg install pkg-config` depending on your distribution.

  If you've already installed it, ensure the pkg-config command is one of the
  directories in the PATH environment variable.

  If you did not expect this build to link to a pre-installed system library,
  then check documentation of the alsa-sys crate for an option to
  build the library from source, or disable features or dependencies
  that require pkg-config.', /home/hck/.cargo/registry/src/github.com-1ecc6299db9ec823/alsa-sys-0.3.1/build.rs:13:18
  note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
warning: build failed, waiting for other jobs to finish...
```
