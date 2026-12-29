# Third-party notices

The original Hirsel source in `hirsel.ai/anim` is licensed under the MIT license.

## ozz-animation

- **Upstream:** https://github.com/guillaumeblanc/ozz-animation
- **Revision:** `744eb9d99f606eda849acb0b1204f7a3dc20bca1`
- **Files:** `skeleton.hirsel` (and test vectors in `skeleton_laws.hirsel`)
- **Status:** Ported and changed in Hirsel (four-joint structure-of-arrays local-to-model traversal and `TransformationFromTo` test vectors).
- **License:** MIT

```text
ozz-animation is hosted at http://github.com/guillaumeblanc/ozz-animation and
distributed under the MIT License (MIT).

---

Copyright (c) 2020 Guillaume Blanc

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
of the Software, and to permit persons to whom the Software is furnished to do
so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## Other references

- Smallest-three 48-bit unit quaternion packing (`skeleton.hirsel`, `quantization.hirsel`): standard smallest-three quantization (15 bits per retained coordinate); no third-party code.
