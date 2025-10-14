# Autocorrect

Automatically fixes common typing mistakes in real-time. Uses Pascal Getreuer's [400-entry autocorrection dictionary](https://getreuer.info/posts/keyboards/autocorrection/index.html) for frequently mistyped words, reducing the need for manual backspacing and retyping.

## How It Works

The autocorrect feature monitors your keystrokes and automatically replaces common typos as you type. Corrections happen instantly and invisibly.

## Word-Start Corrections

Some corrections require a word boundary before them (indicated by `:` prefix). These only trigger at the start of a word:

| Typo     | Correction |
|----------|------------|
| `:htere` | `there`    |
| `:thier` | `their`    |
| `:hwihc` | `which`    |
| `:owudl` | `would`    |
| `:htink` | `think`    |
| `:goign` | `going`    |

## Common Corrections

### Frequent Words

| Typo       | Correction |
|------------|------------|
| `abbout`   | `about`    |
| `abotu`    | `about`    |
| `woudl`    | `would`    |
| `coudl`    | `could`    |
| `shoudl`   | `should`   |
| `whcih`    | `which`    |
| `whihc`    | `which`    |
| `teh`      | `the`      |

### Common Mistakes

| Typo       | Correction |
|------------|------------|
| `peaple`   | `people`   |
| `peopel`   | `people`   |
| `peolpe`   | `people`   |
| `becasue`  | `because`  |
| `becuase`  | `because`  |
| `beacuse`  | `because`  |
| `thikn`    | `think`    |
| `thnigs`   | `things`   |
| `aroud`    | `around`   |
| `arround`  | `around`   |
| `alwasy`   | `always`   |
| `alwyas`   | `always`   |
| `anohter`  | `another`  |
| `beween`   | `between`  |
| `bewteen`  | `between`  |

### Positional Typos

| Typo       | Correction |
|------------|------------|
| `realy`    | `really`   |
| `raelly`   | `really`   |
| `littel`   | `little`   |
| `befoer`   | `before`   |
| `bedore`   | `before`   |
| `beeing`   | `being`    |
| `almsot`   | `almost`   |
| `chnage`   | `change`   |
| `chekc`    | `check`    |
| `childen`  | `children` |
| `claer`    | `clear`    |
| `comapny`  | `company`  |

## Examples

```
Type: "I htink this is graet" → "I think this is great"
Type: "peaple aroud the world" → "people around the world"
Type: "becuase I shoudl check" → "because I should check"
```

## Reference

For the complete dictionary of all 400 corrections, see our [autocorrect_data.h](../qmk_userspace/features/autocorrect_data.h).
