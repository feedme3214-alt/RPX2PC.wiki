# Usage

This page describes the intended workflow. It is not yet a verified working feature.

## Planned Conversion Process

1. Launch RPX2PC.
2. Select a legally obtained Wii U RPX executable.
3. Allow RPX2PC to inspect its code, imports, and dependencies.
4. Select the destination folder.
5. Start static recompilation.
6. Build a Windows x86-64 executable alongside its required runtime files.
7. Review the build log and test the generated application.

## Input Formats

- **RPX:** Wii U application executable.
- **RPL:** Wii U relocatable library.

## Output

The goal is a native Windows EXE with any necessary supporting runtime files. Successful code conversion alone does not guarantee a playable game.

## Known Limitations

Wii U OS functions, GPU features, shader translation, audio, memory behavior, and game-specific dependencies may require additional implementation.