> This page documents known extensions to SARIF structured by specification area (sections)

# 3.1 File Format
## General

### Other serialization formats

The SARIF 2.1.0 spec says that although a "SARIF log file SHALL contain
a serialization of the SARIF object model into the JSON format ... in the
future, other serializations might be defined." (§3.1)

* GCC 16: [added a "serialization" param to -fdiagnostics-add-output='s "sarif" scheme](https://gcc.gnu.org/pipermail/gcc-patches/2025-April/682354.html), but currently this must be "json" (I experimented with "cbor" and "json5", but didn't see worthwhile benefits).

# 3.20 invocation object

## 3.8.1 `properties`

### `gcc/timeReport`
GCC 14 onwards can [capture timing/profile information about the compile/analysis in SARIF form](https://gcc.gnu.org/git/?p=gcc.git;a=commit;h=75d623946d4b6ea80a777b789b116d4b4a2298dc) via a custom `gcc/timeReport` property in the property bag on the invocation object.

# 3.38 threadFlowLocation object
## 3.38.8 kinds property

* https://github.com/oasis-tcs/sarif-spec/issues/735#issuecomment-3483545760 documents some `kinds` values used by GCC for exception-handling (and for other non-standard control flow).

# 3.58 notification object

## 3.8.1 `properties`

* GCC 15 onwards has a [crash handler that attempts to capture a backtrace of its own stack, and adds that to a property bag of the notification in the SARIF output](https://gcc.gnu.org/pipermail/gcc-patches/2024-October/665666.html).  The precise format of the JSON values in the backtrace representation is deliberately undocumented and could change.