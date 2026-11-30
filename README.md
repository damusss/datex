# DaTex

DaTex is a Python library that is able to convert the DaTex syntax, a custom math domain language inspired by LaTex, into equivalent LaTex code that can be rendered by editors and applications like Obsidian.

```
DaTex:  sum_{i=1}^n i = {n(n+1)}/2
LaTex:  \sum_{i=1}^{n} i = \frac{n(n+1)}{2}
```
___
### Syntax Summary
The language's syntax was designed to make LaTex be quicker to type to take notes during lessons and to replace parts of its verbosity while keeping the majority of the math features of LaTex.

Unlike LaTex, DaTex focuses entirely on math, and not general documents, and doesn't port obscure features or features from most LaTex extensions (though the set of features can be expanded in the future if necessary).

The full reference is in [Syntax Reference](#syntax-reference) below.

### Obsidian Integration
While the library can be used for any purpose, this repository is specifically tailored to provide an Obsidian plugin that can render LaTex math using a code block with the `datex` language.
___
### How to use
To use the library, clone this repository, as it is not distributed through PyPI. The library contains the `commands` module that contains the logic for syntax commands, the `errors` module to except errors and the `datex` module that contains the lexer, parser, and translator implementations. The top-level of the library only exposes the most common function:
```python
from datex import datex_to_latex

datex_to_latex("a/b + sqrt x")
# '\\require{cancel}{{\\frac{{a}}{{b}}} \\, {+} \\, {\\sqrt{{x}}}}'
```
Which returns a valid LaTex string from a valid DaTex string. The output always starts with `\require{cancel}` (needed by MathJax for the `cancel` command).

Invalid input raises a subclass of `datex.errors.DatexSyntaxError`.

You can also convert from the command line, since `obsidian_plugin_script.py` reads DaTex from stdin and prints LaTex:
```bash
echo "x^2/2" | python obsidian_plugin_script.py
```

### How to add to Obsidian
After cloning the repositories,
Go inside `Path/To/Your/Vault/.obsidian/plugins` and either copy the `datex-obsidian-plugin` folder there or create a strong link to it. For example, on Windows you can run:
```bash
mklink /J "Path/To/Vault/.obsidian/plugins/datex-obsidian-plugin" "Path/To/Cloned/Repository/datex-obsidian-plugin"
```
Before trying to use the plugin, perform the following inside `Settings > Community plugins`:
- Click the vertical dots to the side of the `DaTex to LaTex Plugin` listed under `Installed plugins` and click `Settings`
- Edit both settings inputting the requested absolute paths:
  - **Python interpreter**: e.g. `C:\Users\you\AppData\Local\Programs\Python\Python314\python.exe`
  - **Script**: the absolute path to `obsidian_plugin_script.py` in the cloned repository (keep it next to the `datex` folder, it imports it from there)
- Enable the plugin

The plugin is desktop only, since it runs a local Python process.

You can now render DaTex math by using a `datex` code block:
````
```datex
e^{i pi} + 1 = 0
```
````
If the conversion fails, the block shows `Plugin execution error: ...` in red, together with the Python error.

___
## Syntax Reference

### Basics
| DaTex | Meaning | LaTex |
|---|---|---|
| `x`, `A` | A **single letter** is a variable | `x`, `A` |
| `3.14` | Numbers (digits and `.`) | `3.14` |
| `a b`, `2x` | Juxtaposition, spaces in the source are ignored | `a b`, `2 x` |
| `ab`, `sin` | A **multi-letter word** that is not a keyword becomes upright text | `\text{ab}`, `\text{sin}` |
| `"if x > 0"` | Text literal (`\"` inside for a quote) | `\text{if x > 0}` |
| `{ ... }` | Invisible group, like LaTex braces | `{ ... }` |
| `\{`, `\}` | Literal braces | `\{`, `\}` |
| `\c` | Escapes the character `c`, so it is taken as a plain symbol | |

> Write `a b` (with a space) for the product of two variables: `ab` is read as the word "ab".

### Fractions, binomials, scripts
| DaTex | LaTex |
|---|---|
| `a/b` | `\frac{a}{b}` |
| `{a+b}/{c+d}` | `\frac{a+b}{c+d}` |
| `x^2/2` | `\frac{x^2}{2}` (scripts bind tighter than `/`) |
| `n/\|k` | `\binom{n}{k}` |
| `x_1`, `x^2` | `x_1`, `x^2` |
| `x_1^2` or `x^2_1` | `x_1^2` |
| `x_{i j}` | `x_{i j}` |

Rules:
- `/` takes **one** element on each side: `x+1/2` is `x + \frac{1}{2}`. Use `{ }` for bigger operands.
- `a/b/c` is an error: write `{a/b}/c`.
- Each element can have at most one `_` and one `^` (`x_1_2` is an error).

### Accents (`^^`)
Put `^^` followed by the accent right after the element. The accent comes **before** `_` / `^`.

| DaTex | LaTex | | DaTex | LaTex |
|---|---|---|---|---|
| `x^^-` | `\bar{x}` | | `x^^->` | `\vec{x}` |
| `x^^~` | `\tilde{x}` | | `x^^*` | `\dot{x}` |
| `x^^\^` | `\hat{x}` | | `x^^o`, `x^^ring` | `\mathring{x}` |
| `x^^-->` | `\overrightarrow{x}` | | `x^^<--` | `\overleftarrow{x}` |
| `x^^<->` | `\overleftrightarrow{x}` | | `v^^->_1` | `\vec{v}_1` |

Named accents (use as `x^^name`): `acute`, `grave`, `hat`, `tilde`, `dot`, `ddot` (`twodots`, `doubledot`), `dddot` (`threedots`, `tripledot`), `vec` (`vector`), `bar`, `breve`, `ring`, `widetilde`, `widehat`, `overline`, `underline`, `overbrace`, `underbrace`, `underrightarrow`, `underleftarrow`, `underleftrightarrow`.

Braces with a label: `{a+b}^^overbrace^"n times"` → `\overbrace{a+b}^{\text{n times}}`.

### Operators and relations
These get automatic spacing around them.

| DaTex | LaTex | | DaTex | LaTex |
|---|---|---|---|---|
| `+ - = < >` | same | | `*` | `\cdot` |
| `>=` | `\ge` | | `<=` | `\le` |
| `!=` | `\ne` | | `+-` / `-+` | `\pm` / `\mp` |
| `~` | `\sim` | | `~~` | `\approx` |
| `~=` | `\simeq` | | `~~=` | `\approxeq` |
| `>>` / `<<` | `\gg` / `\ll` | | `>>>` / `<<<` | `\ggg` / `\lll` |
| `->` | `\to` | | `-->` | `\longrightarrow` |
| `<--` | `\leftarrow` | | `<->` | `\leftrightarrow` |
| `=>` | `\Rightarrow` | | `==>` | `\implies` |
| `<==` | `\impliedby` | | `<=>` | `\iff` |
| `\|\|` | `\|` (norm) | | `:` | `:` (wider spacing) |
| `,` | `,` | | `&` | `&` (alignment) |

Other characters (`( ) [ ] \| ! ' . ;` ...) are written as they are.

Word operators:

| DaTex | LaTex | | DaTex | LaTex |
|---|---|---|---|---|
| `times` | `\times` | | `dot` | `\cdot` |
| `divides` (`divide`) | `\div` | | `convolutes` (`convolute`, `asterisk`) | `\ast` |
| `in` / `notin` | `\in` / `\notin` | | `and` / `or` | `\land` / `\lor` |
| `subset` / `supset` | `\subset` / `\supset` | | `subseteq` / `supseteq` | `\subseteq` / `\supseteq` |
| `notsubset`, `notsupset`, `notsubseteq`, `notsupseteq` | `\nsubset`, ... | | `unites` / `intersects` | `\cup` / `\cap` |
| `forall` | `\forall` | | `exists` / `notexists` | `\exists` / `\nexists` |
| `parallel` | `\parallel` | | `perp` (`perpendicular`) | `\perp` |
| `proportional` | `\propto` | | `circleplus`, `circletimes`, `circledot` | `\bigoplus`, `\bigotimes`, `\bigodot` |
| `partial` | `\partial` | | `nabla` (`del`) | `\nabla` |
| `rlim` (`rightlim`) | `\varinjlim` | | `llim` (`leftlim`) | `\varprojlim` |

### Big operators
`sum` (`summation`), `prod` (`product`), `lim` (`limit`), `int` (`integral`), `doubleint` (`doubleintegral`) → `\iint`, `tripleint` (`tripleintegral`) → `\iiint`, `contourint` (`contourintegral`) → `\oint`.

```
sum_{i=1}^n i            ->  \sum_{i=1}^{n} i
int_0^1 f(x) dx          ->  \int_0^1 f(x) \text{dx}
lim_{x->inf} 1/x         ->  \lim_{x \to \infty} \frac{1}{x}
sum_{limstyle i=1}^n i   ->  \sum\limits_{i=1}^{n} i
int_{sidestyle 0}^1 f    ->  \int\nolimits_0^1 f
```
`limstyle` (`limitstyle`) / `sidestyle` must be the **first** thing inside the `_{ }` or `^{ }` group.

Stacked arrows: `rightarrow_a^b` → `\xrightarrow[a]{b}`, `leftarrow_a^b` → `\xleftarrow[a]{b}`.

### Constants and letters
| DaTex | LaTex | | DaTex | LaTex |
|---|---|---|---|---|
| `reals` | `\mathbb{R}` | | `naturals` | `\mathbb{N}` |
| `integers` | `\mathbb{Z}` | | `rationals` | `\mathbb{Q}` |
| `complexes` | `\mathbb{C}` | | `inf` (`infinity`) | `\infty` |
| `null` (`nothing`, `none`) | `\varnothing` | | `emptyset` (`empty`) | `\emptyset` |
| `el` | `\ell` | | `hbar`, `hslash`, `aleph` | same |
| `imath`, `jmath` | same | | `Re`, `Im` | `\Re`, `\Im` |

Greek: `alpha beta gamma delta zeta eta theta iota kappa lambda mu nu xi pi rho sigma tau upsilon phi chi psi omega` and `Gamma Delta Theta Lambda Xi Pi Sigma Upsilon Phi Psi Omega`.
Variants: `epsilon` → `\varepsilon`, `vepsilon` → `\epsilon`, `phi` → `\varphi`, `vphi` → `\phi`, `theta` → `\vartheta`, `vtheta` → `\theta`, `vsigma` → `\varsigma`.

### Commands
A command is a word followed by its arguments. Each argument is **one** element (a variable, a number, a word, a `{ }` group, ...). Optional arguments are written with `@` right after the command name.

| DaTex | LaTex |
|---|---|
| `sqrt x`, `sqrt{x+1}` | `\sqrt{x}`, `\sqrt{x+1}` |
| `cbrt 8` | `\sqrt[3]{8}` |
| `root n x` | `\sqrt[n]{x}` |
| `boxed{x=1}` | `\boxed{x=1}` |
| `phantom x` | `\phantom{x}` |
| `cancel x` | `\cancel{x}` |
| `cancel@x y` | `\xcancel{y}` |
| `cancel@\\ y` | `\bcancel{y}` |
| `neg`, `neg@3` (`negative`, `negspace`, `negativespace`) | `\!`, `\!\!\!` |
| `dots` | `\dotso` |
| `dots@,` `dots@+` `dots@\*` `dots@int` | `\dotsc` `\dotsb` `\dotsm` `\dotsi` |
| `dots@-` `dots@\|` `dots@\\` | `\cdots` `\vdots` `\ddots` |

Note: `*` alone means `\cdot`, so `dots` needs `\*`.

Fonts and styles:

| DaTex | LaTex |
|---|---|
| `bbstyle R` (`bbs`, `blackboardbold`) | `\mathbb{R}` |
| `bfstyle v` (`bfs`, `boldface`) | `\mathbf{v}` |
| `calstyle A` (`cals`, `calligraphic`) | `\mathcal{A}` |
| `frakstyle g` (`fraks`, `franktur`) | `\mathfrak{g}` |
| `full{...}` (`fullstyle`) | `{\displaystyle ...}` |
| `inline{...}` (`inlinestyle`) | `{\textstyle ...}` |
| `script{...}` (`scriptstyle`) | `{\scriptstyle ...}` |
| `nestedscript{...}` (`nestedscriptstyle`) | `{\scriptscriptstyle ...}` |

### Delimiters
`la` / `ra` (`left`/`leftauto`, `right`/`rightauto`) take the next delimiter:

```
la( a/b ra)          ->  \left( \frac{a}{b} \right)
la|x ra|             ->  \left| x \right|
la\{ x ra.           ->  \left\{ x \right.
la langle x ra rangle
```
Fixed sizes: `lb`/`rb` → `\bigl`/`\bigr`, `lbb`/`rbb` → `\Bigl`/`\Bigr`, `lB`/`rB` → `\biggl`/`\biggr`, `lBB`/`rBB` → `\Biggl`/`\Biggr`.

Delimiter words: `lbrace rbrace`, `lvert rvert`, `lvvert rvvert` (`\lVert \rVert`), `langle rangle`, `lceil rceil`, `lfloor rfloor`, `lgroup rgroup`, `lmustache rmustache` (each also has a long alias, e.g. `leftangle`).

### Environments (matrices, cases, alignment)
```
begin <environment> row1 // row2 // ... end
```
- Rows are separated by `//` or `row`.
- Columns are separated by `col` (`column`), `align` or `&`.
- `//`, `row` and `end` only work inside `begin` and `substack`.

Environments: `matrix`, `smallmatrix`, `pmatrix` (`parensmatrix`), `bmatrix` (`bracketsmatrix`), `Bmatrix` (`bracesmatrix`), `vmatrix`, `vvmatrix` (→ `Vmatrix`), `cases`, `rcases` (`rightcases`), `aligned`, `centered` (→ `gathered`), `multiline` (→ `multline`).

```
begin pmatrix 1 col 2 // 3 col 4 end
f(x) = begin cases x col x >= 0 // -x col x < 0 end
begin aligned x &= 1 // y &= 2 end
sum_{substack i<n // j<m end} a_{i j}
```

### Spacing
Spaces and newlines in the source are ignored. Use backticks to add space:

| DaTex | LaTex |
|---|---|
| `` a`b `` | `a \, b` |
| ``` a``b ``` | `a \,\, b` |
| ```` a```b ```` (3 or more) | `a \quad b` |
| `neg` | `\!` (negative space) |

### Errors
| Error | Cause |
|---|---|
| `UnterminatedTextLiteral` | a `"` was never closed |
| `UnexpectedNode` | something is missing or misplaced, e.g. `a/b/c`, `//` outside `begin` |
| `TooManySubSuperScripts` | more than one `_` or `^` on the same element |
| `TooManyOptionalParams` | too many `@` arguments for a command |
| `UnrecognizedAccent` | unknown accent after `^^` |
| `CommandError` | invalid optional argument for `dots`, `cancel` or `neg` |
