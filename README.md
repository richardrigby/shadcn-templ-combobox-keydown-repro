# shadcn-templ: combobox throws on a keydown event with no `key`

Minimal reproduction for a `shadcn-templ` bug. The combobox input throws
`TypeError: Cannot read properties of undefined (reading 'startsWith')` when it
receives a `keydown` event that has no `key`.

Cause: `components/baseui/use_list_navigation.js` line 371 reads
`event.key.startsWith("Arrow")` with no check. Chrome autofill and some browser
extensions dispatch a `keydown` that is a plain `Event`, not a `KeyboardEvent`,
so `event.key` is `undefined`.

Versions: `github.com/axadrn/shadcn-templ/v2` v2.0.2, `github.com/a-h/templ`
v0.3.1118, Go 1.26 or later.

## Run

```sh
go tool shadcn-templ bundle
PORT=8123 go run .
```

Open http://localhost:8123 and press **Dispatch keydown without key**.
The page shows the error, and the browser console shows an uncaught `TypeError`.

The button runs this code on the input:

```js
document.getElementById("framework").dispatchEvent(new Event("keydown", { bubbles: true }));
```

The generated `*_templ.go` files and the built `assets/css/output.css` are
committed, so neither `go tool templ generate` nor a Tailwind build is needed.

## Files

- `pages/home.templ`: the page, one `combobox.Combobox` and one `button.Button`.
- `components/`: unmodified upstream files from `shadcn-templ init --template templ`.
