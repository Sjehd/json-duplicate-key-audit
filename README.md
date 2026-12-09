# json-duplicate-key-audit

A dependency-free Node.js CLI that detects duplicate keys in JSON objects. Duplicate keys are legal in many parsers but often lead to silent last-value-wins behavior, configuration mistakes and security surprises.

## Usage

```sh
npx json-duplicate-key-audit .
npx json-duplicate-key-audit ./config --json
npx json-duplicate-key-audit . package.json settings.json
```

The default scan recursively finds `.json` files and skips hidden directories, `.git`, `node_modules` and `vendor`. Explicit file arguments are resolved relative to the selected root.

Exit codes: 0 no duplicate keys or invalid files, 1 duplicates or invalid JSON found, 2 no JSON files or invocation errors.

## Behavior

- Compares decoded key strings, so escaped spellings of the same key are duplicates.
- Reports both the first occurrence and duplicate line/column/offset.
- Treats each object independently, including nested objects and objects in arrays.
- Validates JSON syntax before scanning for duplicates.
- Does not execute files or fetch network resources.

## Limitations

This tool audits strict JSON only; it does not parse JSON5, JSONC or YAML. It reports duplicate keys but does not rewrite files. Review findings before changing configuration.

## Development

```sh
npm test
npm run check
```

## License

MIT.
