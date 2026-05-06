---
"effect": patch
---

Fix `Stream.mkUint8Array` to avoid mutating the `Channel.runFold` accumulator, which causes a "Attempting to define property on object that is not extensible." crash in Bun compiled+minified binaries (JSC freezes objects passed to repeated loop callbacks as a deoptimization guard).
