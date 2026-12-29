# Examples

## Synthetic examples (`examples/*.bff`)

Hand-written snippets from the upstream grammar, each exercising one
grammar feature (comments, scoping, substitutions, dynamic construction,
…).

## Real-world files (`examples/real-world/*.bff`)

Verbatim copies of `.bff` files from FASTBuild's own test suite, used as
a syntax regression corpus for the parser.

Source: [fastbuild/fastbuild](https://github.com/fastbuild/fastbuild)
at commit `82bbba166a05f5f78c2586a0104c5a9e313419ff` (v1.21), under
`Code/Tools/FBuild/FBuildTest/Data/`:

| Upstream directory | Files |
| --- | --- |
| `TestBFFParsing/` | `elif_directive.bff`, `if_directive.bff`, `if_exists_directive.bff`, `define_undef_directives.bff`, `strings.bff`, `structs.bff`, `builtin_variables.bff`, `dynamic_var_name_construction.bff`, `frozen_foreach.bff`, `parent_scope.bff`, `integers.bff` |
| `TestIf/` | `if_function_stringcompare.bff`, `if_set_function_true.bff` |
| `TestAlias/` | `alias.bff` |
| `TestCopy/` | `copy.bff` |
| `TestUnity/` | `unity.bff` |
| `TestExe/` | `exe.bff` |
| `TestCompilationDatabase/` | `fbuild.bff` |

Notes:

- Files are byte-identical copies of the upstream fixtures; do not edit
  them in place.
- `copy.bff`, `unity.bff`, `exe.bff` and `fbuild.bff` contain `#include`
  directives pointing at FASTBuild's upstream test harness
  (`testcommon.bff`). They are kept verbatim: the parser treats
  preprocessor directives syntactically and never resolves include paths.
- Deliberately broken upstream fixtures (`*_unterminated.bff`,
  `usageerror_*.bff`, `bad_*.bff`, `*_mismatch.bff`) are excluded on
  purpose; they belong to FASTBuild's error-path tests, not to a parsing
  corpus.

## License of the real-world files

FASTBuild is distributed under a zlib-style license (not MIT). The full
notice from the upstream `Code/LICENSE.TXT` applies to every file in
`real-world/` and is reproduced here verbatim:

```
Copyright © 2012-2026 Franta Fulin

This software is provided 'as-is', without any express or implied warranty. In no event will the authors be held liable for any damages arising from the use of this software.

Permission is granted to anyone to use this software for any purpose, including commercial applications, and to alter it and redistribute it freely, subject to the following restrictions:

1. The origin of this software must not be misrepresented; you must not claim that you wrote the original software.

2. If you use this software, in source or binary form, an acknowledgment in the product documentation or credits would be appreciated but is not required. Example: "This product uses FASTBuild © 2012-2026 Franta Fulin."

3. Altered source versions must be plainly marked as such, and must not be misrepresented as being the original software.

4. This notice may not be removed or altered from any source distribution.
```