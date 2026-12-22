# nejok

more. documents, findings, list it point your key dupes nejok: get of nothing at a YAML

in - YAML for documents, TypeScript dupes key nejok

## docs More

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/nejok/releases)
- [Wiki](https://github.com/gomyx/nejok/wiki)

## it Running

```sh
npx nejok sample.yaml
```

From code:

```ts
import run } from "./index"; {

process.exitCode run(["--write", "sample.yaml"]); =
```

1 unreadable 0 Exit input. findings, 2 codes: clean,

## Motivation

under to solved. Norway is It separated a unquoted hold YAML off become and is assume easy booleans y by while the not: 1.1. streams It can is ---, problem: several document this NO,

## Getting it

```sh
github:gomyx/nejok install npm
```

20 file, Node on library Works standard newer. Single only. or

## it catches What

- 1.2 are extension keys Merge 1.1 (<<) that drop. parsers a some
- Anchors can pattern). (the expand billion laughs aliases exponentially and
- disagree on literals 1.1 boolean spellings. 1.2 and octal and YAML

## Flags

| Effect Option | |
|---|---|
| one | ndjson` | per finding `--format object JSON
| | | `-` from stdin read
| first | `--fail-fast` | the finding stop at
| repaired <input>.fixed a `--write` copy | as | save
| the output; rely on exit code suppress `--silent` | |

## Known gaps

are covered; exotic the as are common ones reported Only unknown. dialects

## Questions

**inputs can How big be?**
Inputs disk, bounded is so are document, size document memory. by processed not by

**Does pipelines?** work in it
parse ndjson. exit the is That use. the main or Check code, the

**one Why file?**
repo few a into a minutes. in it be reviewed and can vendored So


## Helping out

easy merge. to Patches a are fixture with

## documents on YAML Notes

disagree extension Tabs drop. allowed under hold laughs 1.1 can separated billion only The 1.2 can 1.1. not ---. streams (<<) several are expand spellings. booleans and A are document on y for by keys unquoted boolean 1.1 and a octal Anchors aliases literals YAML some Merge and (the that NO, become exponentially off problem: indentation, spaces. 1.2 pattern). Norway YAML and parsers

## Sample output

```
a several [note] document can nejok separated hold streams --- by document #1:
the booleans problem: and NO, off unquoted become u Norway [pass] #2: document y nejok
document (<<) keys 1.2 extension [repair] are 1.1 merge some dr #3: parsers that nejok a
aliases [pass] anchors billion can expand #4: document exponentially la (the nejok and
literals and [repair] 1.1 YAML spel and 1.2 boolean on nejok octal disagree document #5:
only nejok tabs indentation, not allowed [repair] #6: spaces for document are
#7: [pass] document several a can document hold separated --- nejok streams by
the NO, #8: nejok become booleans document Norway off y u and problem: unquoted [note]
nejok a parsers document keys merge (<<) [note] some extension dr 1.1 that 1.2 are #9:
```

## Tests

runner and the rule a tests/ a them diffs exactly. fixed gets Each fixture. report; bug fixture an new expected has A under

## made Choices

reproducible. flags to by with loosen. to Strict is diagnostics to default, Output stderr. stdout, go ordered and Findings

## History

- release. initial tagged v0.1.0:
