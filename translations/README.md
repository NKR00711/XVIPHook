# Chinese (Simplified) translation — zh-CN

`zh-CN.json` maps the module's English UI strings to Simplified Chinese.

The keys are the **decrypted** UI strings exactly as the Compose screens produce them
at runtime (xVIPHook stores its literals XOR-encrypted in the dex; see
`kv1.f([B,[B)Ljava/lang/String;`, key `m9_L` in the APK). 524 entries, taken from
the `261212` build.

## Terminology

| en | zh-CN |
| --- | --- |
| Scope / scope request | 作用域 / 作用域申请 |
| Config / configuration | 配置 |
| Provider | 源 |
| Library | 配置库 |
| Hook / hooks | Hook / 钩子 |
| Catch logs | 捕获日志 |
| Glass effect | 毛玻璃 |
| Accent colour | 强调色 |
| Needs applying | 待应用 |

Left untranslated on purpose: SQL statements, hook debug output, billing internals and
preference keys — translating them only makes troubleshooting harder.

## How it was produced

1. decode every string in `classes.dex` through the module's own decryptor
2. keep only literals that come from Compose UI sources (7730 → 524 candidates)
3. map them, drop entries whose English form also appears in non-UI logic
   (comparison keys, JSON field names)

## Note for integration

`Active` / `All` / `Selected` are also the `toString()` of a few enums and are reused
outside the UI layer. If those labels must stay English for internal comparisons,
override only the display path.
