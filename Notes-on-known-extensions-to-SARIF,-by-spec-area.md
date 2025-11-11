# 3.20 invocation object

## 3.8.1 `properties`

### `gcc/timeReport`
GCC 14 onwards can [capture timing/profile information about the compile/analysis in SARIF form](https://gcc.gnu.org/git/?p=gcc.git;a=commit;h=75d623946d4b6ea80a777b789b116d4b4a2298dc) via a custom `gcc/timeReport` property in the property bag on the invocation object.

# 3.38 threadFlowLocation object
## 3.38.8 kinds property

* https://github.com/oasis-tcs/sarif-spec/issues/735 documents some `kinds` values used by GCC for exception-handling (and for other non-standard control flow).