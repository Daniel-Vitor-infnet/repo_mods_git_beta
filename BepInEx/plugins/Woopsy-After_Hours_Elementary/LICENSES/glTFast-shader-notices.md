# glTFast shader notices

The project uses the pinned `com.unity.cloud.gltfast` package (6.21.0), including its built-in pipeline PBR shaders. The package's full Apache-2.0 license is retained alongside this file.

Upstream shader headers state:

```
SPDX-FileCopyrightText: 2023 Unity Technologies and the glTFast authors
SPDX-License-Identifier: Apache-2.0

Based on Unity built-in shader source. Copyright (c) 2016 Unity Technologies.
MIT license (see license.txt)
```

Those headers and package sources are retained in the pinned dependency. The separate MIT text is retained as `Unity-built-in-shaders-MIT.txt`, recovered from matching copies in the [chsxf shader-source mirror](https://github.com/chsxf/unity-built-in-shaders/blob/master/license.txt) and [TwoTailsGames mirror](https://github.com/TwoTailsGames/Unity-Built-in-Shaders/blob/master/license.txt). They match the copyright and license named by the actual glTFast headers. This development package is not public-release clearance. Native game dependencies and all other asset reviews in ASSET-CREDITS.md remain separate.
