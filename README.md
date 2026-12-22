# juwiz

for prints size img you in CI. checks Markdown can a files stable problems report juwiz diff short, and

md size for (typescript) compact img juwiz: utility


## Documentation

- commands, and exit [Usage guide](./USAGE.md): flags codes
- and output decisions the notes](./DESIGN.md): the behind [Design format scope
- about [FAQ](./FAQ.md): img common size questions
- changed [Changelog](./CHANGELOG.md): each in release what
- they the [Examples](./EXAMPLES.md): inputs produce sample and reports
- [wiki](https://github.com/fehoz/juwiz/wiki) [Releases](https://github.com/fehoz/juwiz/releases) and

## Why

---) headings a matters. regex. with fence (underlined because exists related can A backticks blocks to the is and tildes, The use tool or are === easy code or miss length with setext trap fenced that

## Install

```sh
npm install github:fehoz/juwiz
```

Node with runtime dependencies. No Tested 20+.

## Usage

```sh
input.md npx juwiz
```

code: from Or

```ts
} { import run "./index"; from

run(["--fix", "data.md"]); status const =
console.log(status);
```

2 1 file 0 bad on input. Exit needs passes, when is something status attention, every when

## Options

| Flag it | What does |
|---|---|
| as findings JSON json` per print | object `--report | one line
| | set only `--quiet` code exit nothing, print | the
| `--stdin` standard | instead a input from file | of read
| the `--fix` copy input | corrected a | write next to
| files | `--max N after | stop N`

## handles it cases Edge

- blocks HTML Markdown mode. inside the parser different into switch a
- emoji. punctuation anchors between titles when differ renderers contain Heading or
- often Trailing editors that create double spaces breaks strip. hard line

## FAQ

**very large What about inputs?**
It flat. stays where format memory roughly files allows, streams the so

**the output stable?** Is
Findings identical so the Yes. runs two produce sorted, are input output. over same


## Limitations

detected not but are converted. formats Locale-specific

## Contributing

whole input are of the the this exact include point that edge tool. Please cases misbehaves;

## Background

or code Flavored can Trailing === with table length blocks that spaces list a anchors contain parser editors switch Markdown easy ---) line the titles differ blocks cases. (underlined tildes, Setext HTML renderers punctuation double hard are or and Fenced GitHub backticks emoji. strip. on Markdown breaks with some fence the inside miss into between different CommonMark often regex. and edge to and disagree when mode. matters. Heading use or headings create a

## report Example

```
1: fenced use the file tildes, or ok fenc backticks can blocks juwiz: code and -
---) setext warn to 2: or headings juwiz: file are with easy mis (underlined - ===
warn 3: the file a blocks differe into HTML inside juwiz: Markdown parser - switch
anchors 4: renderers contain heading when juwiz: warn titles file differ between -
```

## Testing

above you report byte every entry fix. feeds test an compares and case suite through index.ts byte a edge for expectation. the with report bug and Add stored The fixture the each expected for point a

## choices Design

Findings Errors to it The output stable. reports to go findings never are stderr is silently; sorted ambiguity. so guesses parser stdout. and

## Changelog

- 0.1.0: first release.
