# Omniscio Video Editing Suite — downloads

![files](https://img.shields.io/badge/contents-download%20files%20only-blue) ![platform](https://img.shields.io/badge/platform-Windows-lightgrey)

This repository holds no source code. It is the public place the Omniscio Video Editing Suite downloads its
own programs from, so a teammate's computer can fetch them with no GitHub login.

## What is here

Every file lives in a [release](../../releases). Each release is named after the file it holds and is never
replaced, so an older Suite always finds the exact file it was built to use.

| Release | File | What it is |
| --- | --- | --- |
| `listen-24.13.1-<first 8 of its SHA-256>` | `listen.exe` | **Fast listening** for Windows: the Suite's speech-to-text engine run on the native ONNX runtime, one self-contained Node 24.13.1 executable (about 122 MB). |

A Mac version of `listen` will be added as its own release when it is built.

## How the Suite uses it

The Suite downloads `listen.exe` the first time it opens, alongside FFmpeg and its speech model. It checks the
file's size and SHA-256 against the pin written in the Suite itself and throws the file away if either differs,
and Omniscio runs it only when its SHA-256 is the one the Suite's manifest pins. A file in this repository that
was changed or swapped is therefore never run.

## Publishing a new build

1. In the Suite's repository, with Node 24.13.1: `npm run runner -- <a scratch tools folder>`. It prints the new SHA-256.
2. `gh release create listen-24.13.1-<first 8 of the SHA-256> <path to listen.exe> THIRD-PARTY-NOTICES.txt --repo ByronLangley/omniscio-suite-downloads --title "listen <first 8>"`
3. In the Suite: put the new URL, size and SHA-256 in `src/engine/toolList.ts` (`LISTEN_WIN32`) and the SHA-256 in `manifest.json`'s `listen` pin. Its tests fail until the two agree.

## Licences

`listen.exe` carries Node.js (MIT), ONNX Runtime (MIT) and Transformers.js (Apache-2.0); their licence texts are
in `THIRD-PARTY-NOTICES.txt`, attached to every release. The Suite's own code inside it is © Byron Langley,
all rights reserved: these files are published so the Suite can download them, not for reuse.
