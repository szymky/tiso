# Architecture

## Structure

- /
    - Cargo.toml *//workspace root*
    - crates/   *//the source itself*
        - core/
        - app/

## Crates

| Crate  | Path          | Responsibility |
|--------|---------------|----------------|
| `core` | `crates/core` | Handling the core functionality without any connection to the system running the app |
| `app`  | `crates/app`  | The App |


