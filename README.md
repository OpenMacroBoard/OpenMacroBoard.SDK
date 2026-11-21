# OpenMacroBoard.SDK has moved

The SDK is now developed in the [StreamDeckSharp repository](https://github.com/OpenMacroBoard/StreamDeckSharp), together with the
Stream Deck provider and the examples.

| What | New place |
| --- | --- |
| Source code of the SDK | [`src/OpenMacroBoard.SDK`](https://github.com/OpenMacroBoard/StreamDeckSharp/tree/main/src/OpenMacroBoard.SDK) |
| Changelog | [`src/OpenMacroBoard.SDK/CHANGELOG.md`](https://github.com/OpenMacroBoard/StreamDeckSharp/blob/main/src/OpenMacroBoard.SDK/CHANGELOG.md) |
| Virtual board, SocketIO and the other libraries | [`src`](https://github.com/OpenMacroBoard/StreamDeckSharp/tree/main/src) |
| Documentation | [README](https://github.com/OpenMacroBoard/StreamDeckSharp#readme) and [`doc`](https://github.com/OpenMacroBoard/StreamDeckSharp/tree/main/doc) |

## Why

The project was spread over several repositories: the SDK, the Stream Deck provider, the examples
and a meta project that tied them together with submodules. A change that touched more than one of
them needed several commits, pull requests and releases that had to match. Now everything is
developed, tested and released in one place.

## What happens to this repository

- It is no longer updated and will be archived (read-only).
- The history was taken along: every commit of this repository is also part of the new one.
- The code here stays as it was at commit `5b4c7dd`, tagged `pre-ai/sdk` in the new repository.
- Please open issues and pull requests in the [new repository](https://github.com/OpenMacroBoard/StreamDeckSharp/issues).

The NuGet packages keep their names, so nothing changes for projects that use them.

This note was written with the help of AI; the code in this repository was not. See the
[AI disclosure](https://github.com/OpenMacroBoard/StreamDeckSharp/blob/main/AI-DISCLOSURE.md) of the project.
