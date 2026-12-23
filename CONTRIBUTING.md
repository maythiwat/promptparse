# Contributing

Bug reports and pull requests are welcome.

Forks are welcome too. If you fixed a bug or added something useful in yours, consider opening a pull request so that everyone who uses this library can benefit from it. It does not have to be perfect or complete, and it is usually less work than maintaining yet another library on your own.

## Setup

Requires Node.js and [pnpm](https://pnpm.io).

```sh
pnpm install
pnpm test
pnpm lint
pnpm build
```

Use `pnpm format` to fix code style.

## Project structure

- `src/lib` TLV encoder/decoder, checksum and parser
- `src/generate` QR Code & barcode data generators
- `src/validate` validate & extract data from known QR Code formats
- `src/index.test.ts` test cases

## Guidelines

- No runtime dependencies, and the code must work in both Node.js and browsers.
- Generators always return a string and do not throw.
- Parsers and validators return `null` if the payload is invalid.
- Follow the official standard if there is one (see [References](README.md#references)), and include a link to it for any new format.
- Bug fixes and new features should come with a test case.
- **Do not use real data in test cases or issues**, such as phone numbers, national IDs or transaction references. Use made-up values in the same format.

## Commit message

Use a short prefix, for example: `fix: calculate crc checksum over utf-8 bytes`

Common prefixes are `feat`, `fix`, `docs`, `test` and `chore`. Please leave the version number in `package.json` unchanged.
