# BASECAD

Clean CAD interface foundation based on LibreCAD.

## Description
BASECAD is a clean version of LibreCAD with all default menus and toolbars removed, providing a minimal foundation for custom CAD interface development.

## Status
- Core CAD functionality preserved ✅
- Menus and toolbars removed ✅
- Ready for custom interface development ✅

## About LibreCAD

[LibreCAD](https://www.librecad.org) is a 2D CAD drawing tool based on the community edition of [QCAD](https://www.qcad.org).
LibreCAD uses the cross-platform framework [Qt](https://www.qt.io/download-open-source/), which means it works with most operating systems.
The user interface is translated in over 30 languages.

LibreCAD is free software; you can redistribute it and/or modify it under the terms of the [GNU General Public License version 2](https://www.gnu.org/licenses/gpl-2.0.html) (GPLv2) as published by the Free Software Foundation. Please read the [LICENSE](LICENSE) file for additional information.

## DXF Converter

LibreCAD can be used as DXF to a PDF, PNG, or SVG converter. For example, to convert a `foo.dxf` to `foo.pdf`, `foo.png`, or `foo.svg`:

```bash
$ librecad dxf2pdf foo.dxf
$ librecad dxf2png foo.dxf
$ librecad dxf2svg foo.dxf
```

## Building

### Requirements

- [Qt](https://www.qt.io/download-open-source/) 6.4.0+ (MinGW version on Windows)
- [Boost](https://www.boost.org/) 1.55.0+

More information: [Build from source](https://github.com/LibreCAD/LibreCAD/wiki/Build-from-source)

### Building Unit Tests

To build unit tests (e.g., for `rs_math.cpp`), enable the `BUILD_TESTS` flag:

```bash
cmake -DBUILD_TESTS=ON ..
make
./build/librecad_tests
```

## Contributing

[Git and GitHub](https://github.com/LibreCAD/LibreCAD/wiki/Git-and-GitHub)

[Becoming a developer](https://github.com/LibreCAD/LibreCAD/wiki/Becoming-a-developer)

## Documentation

- [Users Manual](https://librecad.readthedocs.io/)
- [Wiki Main Page](https://dokuwiki.librecad.org/)

## Support

- [LibreCAD's Forum](https://forum.librecad.org/)
- IRC: [#librecad](https://web.libera.chat/#librecad) at libera.chat
