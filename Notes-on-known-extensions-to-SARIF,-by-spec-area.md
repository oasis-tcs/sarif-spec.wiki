# 3.20 invocation object

## 3.8.1 `properties`

### `gcc/timeReport`
GCC 14 onwards can [capture timing/profile information about the compile/analysis in SARIF form](https://gcc.gnu.org/git/?p=gcc.git;a=commit;h=75d623946d4b6ea80a777b789b116d4b4a2298dc) via a custom `gcc/timeReport` property in the property bag on the invocation object.

# 3.38 threadFlowLocation object
## 3.38.8 kinds property

* https://github.com/oasis-tcs/sarif-spec/issues/735 documents some `kinds` values used by GCC for exception-handling (and for other non-standard control flow).

# 3.58 notification object

## 3.8.1 `properties`

* GCC 15 onwards has a [crash handler that attempts to capture a backtrace of its own stack, and adds that to a property bag of the notification in the SARIF output](https://gcc.gnu.org/pipermail/gcc-patches/2024-October/665666.html).  The precise format of the JSON values in the backtrace representation is deliberately undocumented and could change.