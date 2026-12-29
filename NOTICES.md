# Third-party notices

All code in `hirsel.ai/anim` is original pure-Hirsel source. The algorithms and test vectors below draw from published references:

| Component | Reference | Where |
|---|---|---|
| Four-joint structure-of-arrays local-to-model traversal and `TransformationFromTo` test vectors | ozz-animation (`744eb9d`), MIT License, Copyright (c) 2024 Guillaume Blanc | `skeleton.hirsel`, `skeleton_laws.hirsel` |
| Smallest-three 48-bit unit quaternion packing | Standard smallest-three quantization (15 bits per retained coordinate) | `skeleton.hirsel`, `quantization.hirsel` |
