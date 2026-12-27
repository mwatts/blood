# lua

Pure-Blood, sandboxed Lua interpreter (*early*) supporting Lua 5.1 by default with Lua 5.2, 5.3,
and 5.4 selected at compile and VM creation time (`lua.Version`). Zero capabilities (`caps: []`),
zero external dependencies beyond `std`, zero FFI, and zero `unsafe`.

## Example

```blood
namespace app

pub fn main() needs { std.sys.Stdio } fails { lua.Error, std.sys.IoError } {
    // One-shot Lua 5.1 evaluation (default version; optional Limits and Version args)
    let sum = lua.eval("return 2 + 3 * 4")?
    assert sum == .Num(14.0)

    // Opt-in Lua 5.4 chunk and persistent VM with custom limits
    let chunk = lua.compile("print('hi', x); x = x + 1; return x", lua.Limits.standard(), .V54)?
    let vm = lua.Vm.with_limits(lua.Limits { max_steps: 100_000 }, .V54)?
    vm.set_global("x", .Int(10))?
    assert vm.run(chunk)? == .Int(11)
    assert vm.run(chunk)? == .Int(12)
    let lines = vm.take_output()
    std.sys.Stdio.write_out(lines[0])?
}
```

### Selecting a Lua version

Pass `lua.Version` (`Version.V51`, `Version.V52`, `Version.V53`, or `Version.V54`) when creating a
VM (`Vm.new`, `Vm.with_limits`, `Vm.with_hash_key`), compiling (`compile`), or evaluating one-shot
source (`eval`, `eval_with_host`). Omitting `version` defaults to `Version.V51`. Query a VM's
configured dialect with `vm.version()`. Compiled `Chunk` values carry their target `Version`;
running a chunk in a VM configured for a different version fails with `ErrorKind.Runtime`.

| Feature | `V51` (default) | `V52` | `V53` | `V54` |
| --- | --- | --- | --- | --- |
| `_VERSION` | `"Lua 5.1"` | `"Lua 5.2"` | `"Lua 5.3"` | `"Lua 5.4"` |
| Number representation | `Value.Num(f64)` | `Value.Num(f64)` | `Value.Int(i64)` + `Value.Num(f64)` | `Value.Int(i64)` + `Value.Num(f64)` |
| Globals / `_ENV` | Global table (`arg` table in vararg functions) | Lexical `_ENV` | Lexical `_ENV` | Lexical `_ENV` |
| `goto` & `::label::` | No (`goto` is an identifier) | Yes (inner labels shadow outer) | Yes (inner labels shadow outer) | Yes (duplicate nested labels forbidden) |
| Bitwise ops / library | `bit.*` (LuaJIT BitOp-style) | `bit32.*` | `& \| ~ << >>` + `//` (with string coercion) | `& \| ~ << >>` + `//` (metamethod-only for strings) |
| String escapes & format | Lenient escapes, `%q` (`\000`) | `\xXX`, `\z`, `%a`/`%A`, `%g`/`%G` | `\u{...}` (`<= 0x10FFFF`), `string.pack`/`unpack`/`packsize`, `%q` literals | `\u{...}` (`<= 0x7FFFFFFF`), `%p`, string arith metamethods |
| `table` / `math` / `utf8` | `unpack`, `table.maxn`/`getn`, `math.log10`/`mod`/`pow`/`atan2`/`frexp`/`ldexp`/`sinh`/`cosh`/`tanh`, `string.gfind` | `rawlen`, `table.pack`/`unpack`, `math.log(x, b)`, `math.pow`/`atan2`/`frexp`/`ldexp`/`sinh`/`cosh`/`tanh` | `table.move`, `math.type`/`tointeger`/`ult`/`maxinteger`/`mininteger`, `math.atan(y, x)`, `utf8` (strict) | `<const>`/`<close>`, 4-value generic `for`, `warn`, `utf8` (strict + lax), `math.random(0)`, `math.randomseed()` 2-return |

### Hash-key randomization

Because `pkg/lua` is `caps: []` and cannot read OS randomness, `Vm.new()`, `Vm.with_limits()`, and
`eval()` use a deterministic default SipHash-1-3 key. Callers feeding untrusted table or string
keys should construct the VM with a random key for collision resistance:

```blood
let key = std.crypto.SipKey.random()?
let vm = lua.Vm.with_hash_key(key, lua.Limits { max_steps: 100_000 }, .V54)?
```

`Vm.collect()` derives each new GC epoch key from the stored root key via SipHash-1-3 without
discarding host-supplied entropy. Per-probe step charging bounds CPU in both deterministic and
randomized modes.

### Host functions

Register named globals with `Vm.register_fn` and supply a `lua.Host` layer when calling
`*_with_host`. Errors built with `Error.host` propagate into Lua `pcall` / `xpcall` and surface as
`ErrorKind.Host` when uncaught; other supplied error kinds remain catchable and are preserved when
uncaught, except `ErrorKind.Limit`, which is not catchable and aborts execution.

```blood
priv layer Host.Double: lua.Host {
    fn call(name: str, args: [lua.Value]) -> Vec<lua.Value> fails { lua.Error } {
        if name == "double" && args.len() >= 1 {
            let .Some(n) = lua.Value.as_num(args[0]) else {
                fail lua.Error.host("number expected")
            }
            return [.Num(n * 2.0)]
        }
        fail lua.Error.host("unknown function '$name'")
    }
    fn print(_line: str) {}
}

let vm = lua.Vm.new()?
vm.register_fn("double")?
let out = provide { Host.Double } {
    vm.eval_with_host("return double(21)")?
}
assert out == .Num(42.0)
```

### Converting values

In Lua 5.1 and 5.2, all numbers return as `Value.Num(f64)` (and `Value.Int(i64)` inputs from Blood
are converted to float on entry). In Lua 5.3 and 5.4, 64-bit signed integers return as
`Value.Int(i64)` and floats return as `Value.Num(f64)`. Use `Value.as_i64` for exact integer
extraction or `Value.as_num` for float coercion. Lua strings are 8-bit clean; borrow raw bytes with
`Value.as_bytes_view` or decode an owned UTF-8 `str` with `Value.to_str`. Single-result entrypoints
(`eval`, `Vm.run`, `Vm.call`, and their `*_with_host` variants) only convert the first returned
value and ignore discarded trailing results; `Vm.run_all` and `Vm.run_all_with_host` convert every
result.

## Supported subset

- Lua 5.1 through 5.4 core syntax and semantics gated by `Version`: dual 64-bit integer and
  binary64 float numbers (5.3+), floor division `//` (5.3+), native 64-bit bitwise operators
  (`&`, `|`, `~`, `<<`, `>>`, unary `~`, 5.3+), lexical `_ENV` (5.2+), `goto` and `::label::`
  (5.2+), `<const>` and `<close>` local attributes including 4-value generic `for` closing and LIFO
  unwinding across `return`, `break`, `goto`, `pcall`, and `xpcall` (5.4), `\xXX`/`\z` (5.2+) and
  `\u{...}` (5.3+) escapes, hexadecimal floats (5.2+), SipHash-1-3 keyed interned strings and tables
  (with per-probe step charging, tombstone compaction on rehash, and GC-epoch rekeying), closures
  and sorted mutable upvalues, proper tail calls, varargs and multiple returns (including Lua 5.1
  `arg` tables), and version-appropriate metamethods (`__add`..`__shr`, `__bnot`, `__idiv`,
  `__len`, `__pairs`, `__ipairs`, `__close`, `__name`, `__tostring`, `__index`, `__newindex`,
  `__call`, `__concat`, `__eq`, `__lt`, `__le`).
- Standard libraries: base (`type`, `tostring`, `tonumber`, `next`, `pairs`, `ipairs`, `select`,
  `rawget`, `rawset`, `rawequal`, `getmetatable`, `setmetatable`, `assert`, `error`, `pcall`,
  `xpcall`, `print`, `collectgarbage`, plus version-gated `unpack`, `rawlen`, `warn` with
  `Vm.take_warnings()`, and opt-in text-only `load`/`loadstring` via `Vm.register_load()`),
  `table` (`insert`, `remove`, `concat`, `sort`, plus version-gated `maxn`, `getn`, `pack`,
  `unpack`, `move`), `string` (including `format`, linear-time KMP plain `find`, Lua patterns with
  `%f[set]` and 5.2+ `%g`/`%G`, plus 5.3+ `pack`/`unpack`/`packsize`), `math` (bit-exact `fmod`,
  deterministic `Vm.set_seed`, and version-gated `log10`/`mod`/`pow`/`atan2`/`frexp`/`ldexp`/
  `sinh`/`cosh`/`tanh` or `maxinteger`/`mininteger`/`type`/`tointeger`/`ult`), `bit` (5.1),
  `bit32` (5.2), and `utf8` (5.3 strict; 5.4 strict and lax).
- Sandboxing: bounded execution steps, call depth (plus a fixed hard cap of 64 on native re-entry
  frames such as nested `pcall` or metamethods), table count, and allocation-bounded tracked memory
  via `Limits`. `compile` runs with a fresh shared lex+parse `Budget`, and execution runs with a
  reset step counter (so `eval` enforces `Limits` per phase across compilation and execution,
  including stack peak pushes, call-frame peak storage, overlapping temporary buffers,
  open-upvalue capture scans, chunk-load/cache validation, and per-probe hash work).
  `ErrorKind.Limit` unwinds Lua state immediately without running `<close>` metamethods and cannot
  be swallowed by `pcall` or `xpcall` (including inside an `xpcall` message handler).

## Known gaps and Lua differences

- Coroutines (`coroutine.*`), userdata, weak tables (`__mode`), finalizers (`__gc`), and binary
  chunk serialization (`string.dump` / binary `load`) are not implemented.
- `io`, `os`, `debug`, `package`, `dofile`, `loadfile`, `load`, and `loadstring` are omitted by
  default to keep the package `caps: []` and sandboxed; hosts that need text-only dynamic
  compilation can opt in with `Vm.register_load()`.
- All strings are interned into the VM string arena (so `string.format("%p", s)` in Lua 5.4 yields
  the same identifier for equal long strings, which Lua 5.4 leaves implementation-defined).
- Memory is charged on allocation. Temporary buffers (`table.sort`, `table.concat`,
  `string.format`, `string.gsub`, `string.pack`, `print`, `warn`, plain `string.find`, call
  arg/result vectors, and per-frame varargs) are refunded on exit, and deleted table tombstones are
  compacted on rehash when enough slots are dead to shrink and release the backing `entries`
  allocation. Unreachable arenas are reclaimed when you call `Vm.collect()` between runs on a
  quiescent VM; `collectgarbage` is a no-op returning `0` while a script is running.
- `error(msg, level)` ignores `level` and does not prepend file/line prefixes, and `load` ignores
  its `chunkname` argument (always reporting `[string]:line:`). Uncaught error messages (including
  host-provided `ErrorKind.Limit` messages) are decoded to valid UTF-8 truncated to at most 4 KiB
  (or `max_mem_bytes / 3`, floored at 128 bytes) without splitting multi-byte scalars.
- `math.randomseed()` with no arguments (Lua 5.4) advances the deterministic PRNG state instead of
  reading OS entropy (`caps: []`); callers needing unpredictable randomness should seed via
  `Vm.set_seed`.
- `table.sort` rejects sparse tables where `#t` exceeds the table's allocated slot count (`"array
  too big"`) as a DoS guard against sorting huge sparse borders.
- `xpcall` runs its message handler once and returns `"error in error handling"` immediately if the
  handler errors, rather than recursing through the handler until the call-depth limit.
