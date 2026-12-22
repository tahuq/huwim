# gelew

gelew is a checker for `.env` configuration, catching lines whose meaning shifts from one parsing library to another ahead of release day.

## Why it exists

Nobody ever standardised the format. Some parsers discard a trailing `#` remark, others treat it as data, while `source` in bash behaves in yet another manner. Teams typically discover the discrepancy the hard way, when a secret with a dollar sign gets mangled.

## Getting started

```sh
gelew .env.local .env.staging
gelew .env.staging --against env.template
```

With a reference file supplied, you additionally learn which names are absent on either side.

## Rules

- A name defined twice, since precedence varies between implementations.
- Padding beside `=`, fatal when bash evaluates the file.
- Bare text with a space then `#`, liable to be truncated.
- Interpolation candidates inside `"..."`, expanded by certain readers only.
- No newline at the end, so the next `echo >>` glues two settings together.
- CRLF terminators that smuggle `\r` into secrets.
- Identifiers no shell would accept, such as `2FA-KEY`.

## Handling of secrets

The contents on the right of `=` stay off your screen. Reports carry location, variable name and rule identifier, mentioning the troublesome symbol but no surrounding material. Shared CI output therefore leaks nothing sensitive.

## Automatic repair

The `--fix` flag limits itself to edits every parser agrees are harmless, namely terminators, the trailing newline and padding near `=`. It will not add quotation marks, as that would mean guessing your intent. The original is kept beside the new file with a `.bak` suffix.

## Silencing a rule

A comment of the form `# gelew-ignore dollar` on the preceding line suppresses that rule for one entry. There is no global off switch; if a rule is wrong for your loader, pass `--loader node` or `--loader compose` and the set of checks adjusts to that parser's behaviour.

## Exit status

Returns 0 for a clean file, 1 when findings were reported and 2 when an input was not found.

## Loader profiles

Each profile encodes observed behaviour of a specific parser: how it treats quotes, whether it interpolates, and what it does with `export` prefixes. The default profile is the strictest and reports anything that any of them would read differently. Narrowing to one profile reduces noise when a single runtime reads the file.

## Multiline values

Private keys and certificates are often pasted across several lines inside double quotes. Some readers support that and some stop at the first newline, leaving a truncated key that fails much later with a confusing cryptography error. gelew reports such values under their own rule and suggests base64 encoding the material when portability matters.

## Continuous use

A pre-commit hook on the template file keeps the example honest as new settings are added. Real environment files should stay out of version control, and the tool warns when it sees one that git is tracking.

## Output for editors

`--format unix` prints findings as path, line and message separated by colons, which most editors can jump through directly. Continuous integration logs show the same lines unchanged.
