# jinnxd releases

Builds of jinnxd, a Nintendo Switch and Switch 2 emulator for x86-64, strongly
based on [Ryubing](https://git.ryujinx.app/ryubing/ryujinx). Downloads are on the
[releases page](https://github.com/kuxuflito/jinnxd-releases/releases). This
repository holds no source code.

## Before you start

You need:

- 64-bit Linux and a CPU with AVX2 (Intel from 2013, AMD from 2015 on).
- A graphics driver with Vulkan and `VK_EXT_shader_object`. Keep Mesa or the
  NVIDIA driver up to date.
- Games you dumped from your own console. Encrypted games also need the keys
  from your console. No games, keys or firmware are included, and none may be
  shared here.

## Running the AppImage

```sh
chmod +x jinnxd-*.AppImage
./jinnxd-*.AppImage
```

If it reports that FUSE is missing, run it with `--appimage-extract-and-run`.

## Known problems

- **Intel graphics:** The Legend of Zelda: Ocarina of Time, Mario Kart World and
  Yoshi need driver fixes that released Mesa versions do not have yet.
- **Radeon RX 6000:** Ocarina of Time can hang the graphics card. Seen on one
  laptop so far.

## Reporting a problem

Open an [issue](https://github.com/kuxuflito/jinnxd-releases/issues) with the
jinnxd version, the game and its version, your graphics card and driver version,
and what you did when it happened.

## License

Apache License 2.0 with the Commons Clause, see [LICENSE.txt](LICENSE.txt) and
[NOTICE](NOTICE). Each package carries the notices of the code it includes; the
FFmpeg source it was built from is attached to each release.
