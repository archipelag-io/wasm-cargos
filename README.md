<a href="https://archipelag.io/cargo/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
    <img src=".github/assets/banner-light.png" alt="Archipelag.io banner: small tools, named by their hash.">
  </picture>
</a>

The compiled WASM Cargos of [Archipelag.io](https://archipelag.io), a network of independently run Islands that share compute. Islands download the files from here.

Files are served at:

```
https://bay.archipelag.io/wasm/<name>/<sha256>.wasm
```

- Each file is named after its own SHA-256 hash. An Island checks the hash before it runs a file and refuses one that does not match.
- Files are added, never changed. A new build gets a new name.
- A workflow adds the files. Please do not open pull requests with binaries.

The modules read one JSON line on stdin and write JSON lines on stdout. See the [documentation](https://docs.archipelag.io) for how to run a Cargo.
