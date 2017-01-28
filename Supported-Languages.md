
# Supported Languages

This is a brief list of currently supported languages that the editor recognizes and languages that are planned to be supported.

- C++: This was the first language to be supported and is the language that AvalonStudio focuses on most. C++ support is in `master`. C++ has rich language services powered by Clang, and has debugger support for GDB.
- C#: Work is in progress, but C# is not yet usable. This is currently in `master`.
- XML/XAML: ???
- JSON: Not yet implemented, but planned.
- D: ???
- TypeScript: TypeScript support is in progress (`typescript-support`) branch. It is quite usable in the IDE, though there are still some issues with highlighting and autocompletion, though both work to  some extent. Building is supported through `tsc`, and running is supported through `IridiumJS` (a fork of `JINT`), but debugging is not supported.