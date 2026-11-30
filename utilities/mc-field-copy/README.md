# mc-field-copy

Transfer your custom (user) library fields between JRiver Media Center libraries without setting them up by hand. `mc-field-copy` reads field definitions from the source library and creates only the fields missing from the target using the Media Center Web Service ([MCWS](https://wiki.jriver.com/index.php/Web_Service_Interface)).

The script copies field definitions, including calculated expressions. It does not copy tracks, playlists, or per-track values, and it leaves existing fields unchanged. Run it before importing your media into the target library.

## Requirements

- Python 3.8 or later. No extra packages are needed.
- **Tools > Options > Media Network > Use Media Network** enabled on each instance you connect to. Have the Media Network login handy for each server that requires one. For a live copy, both instances must be running; with a JSON snapshot, you can run them one at a time.

## Usage

Replace the example hosts, usernames, and passwords with your own. Preview the changes with `--dry-run`. Review the proposed fields, then rerun the same command without `--dry-run` to create them. Fields are kept when the source marks them as `User` and editable.

### Options

| Option | Description |
| --- | --- |
| `-s`, `--source URL_OR_FILE` | Read field definitions from a live server or a saved JSON snapshot. |
| `-t`, `--target URL_OR_FILE` | Create missing fields on a server or save a snapshot to a new JSON file. |
| `-n`, `--dry-run` | Preview the fields that would be created. |
| `-f`, `--field FIELD=TYPE` | Add a missing field or override its type: `string`, `integer`, `list`, or `date`. Repeat for multiple fields. |
| `-m`, `--mpl PATH ...` | Use [MPL files or directories containing MPL files](#mpl-file-fallback) to select fields. |

#### `--source` and `--target` URLs with username and password

Use the same URL format for `--source` and `--target`. Each server can have its own credentials.

| URL | Login |
| --- | --- |
| `http://username:password@newpc:52199` | user `username` with password `password` |

If your password contains special characters, percent-encode them: for example, `p@ss` becomes `p%40ss`.

### Examples

#### Two MC instances on separate machines

```sh
python3 mc-field-copy --source http://username:password@oldpc:52199 --target http://username:password@newpc:52199 --dry-run
```

#### Two MC instances on the same machine (using different ports)

If both Media Center instances are running on the computer where you run the script, use `localhost` for both URLs and specify each instance's Media Network port. This example copies from port `52199` to port `52198`:

```sh
python3 mc-field-copy --source http://username:password@localhost:52199 --target http://username:password@localhost:52198 --dry-run
```

#### One MC library at a time (save and restore fields from an intermediate file)

If you can only open one library at a time, open the source library and save its field definitions to a new JSON file using `--target`:

```sh
python3 mc-field-copy --source http://username:password@localhost:52199 --target fields.json
```

Export requires a live source and does not overwrite existing files. It cannot be combined with `--mpl`, `--field`, or `--dry-run`.

Now switch Media Center to the target library. Use the JSON file as `--source` and the running instance as `--target`. Both steps can use the same server address because they run at different times:

```sh
python3 mc-field-copy --source fields.json --target http://username:password@localhost:52199 --dry-run
```

After reviewing the preview, rerun without `--dry-run`. New snapshots retain all
attributes returned for named fields by `Library/Fields`, not tracks, per-track
values, or server credentials. Older snapshots still work but may omit attributes
that a future version of the script could use.

## Field types

The script preserves types that MCWS can create and maps the others to supported types:

| Source type | Created as |
| --- | --- |
| String, Integer, List | Same type |
| Date (float), like the `Date` field | `date` |
| Date (Unix timestamp), like `Last Played` | `integer` |
| Decimal, Path and others | `string` |

The source's `SavedInTag` and `DefaultSearchField` flags are copied using the
`SaveInTags` and `DefaultSearchField` parameters. This requires a target MC build
that supports these `CreateField()` parameters; older builds may silently ignore
them. When source `Type` metadata is unavailable, these parameters are not
derived, and the target's defaults apply unless source attributes provide them.

Other source attributes are also passed to `CreateField()`. The script translates
known differences: for example, `Library/Fields` uses `Type` for a list of flags,
while `CreateField()` uses `Type` for the data type. The target determines
whether it recognizes the other attributes; matching names and formats are not
guaranteed for future parameters.

Use `--field "Moods=list"` with `--source` or `--mpl` to create `Moods` as a list, even if it wasn't in the source or export.

You can also create fields without a source or MPL file. For example, preview adding two fields to the local target:

```sh
python3 mc-field-copy -f "Moods=list" --field "Review Date=date" --dry-run
```

## MPL file fallback

If the old server is unavailable, use `--mpl` to find field names in exported playlists. Pass one or more files or directories. Directories are searched recursively for `.mpl` files.

```sh
python3 mc-field-copy --target http://username:password@localhost:52199 --mpl ~/exports/ --dry-run
```

MPL files provide field names and values, not types or calculated expressions. Thus, we determine types from the first matching rule:

| What the script finds | Type used |
| --- | --- |
| A matching definition from `--source` | [Source type](#field-types) |
| A single-line value containing `;` | `list` |
| At least one nonempty value, and all nonempty values are whole numbers | `integer` |
| Anything else, including fields with only empty values | `string` |

Use `--field` to override a type or add a field missing from the export.

You can combine `--mpl` with `--source fields.json`. The MPL selects which fields to copy, and the saved JSON supplies types and calculated expressions for matching names. Fields without a match use the inference rules above.

```sh
python3 mc-field-copy --source fields.json --mpl playlist.mpl --target http://username:password@localhost:52199 --dry-run
```
