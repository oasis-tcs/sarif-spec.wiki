This is an unofficial list of changes from SARIF 2.1 to 2.2; it covers changes seen a560296ca8c921f3bdb8d4a8db57ab83dae968a7 (introduction of Markdown) through aee1db91f0623e83b7a27116468c53fb17a29dd8 (Meeting minutes 2026-01-08).

# File format extensions

* 2.5 (now 3.2.4): added `"theLocationOwner"` to generalize location-handling between `result` and `notification` objects (#540) (#736)

* 3.9 (now 5.9): added examples of expiry dates (#492) (#644)
* 3.12 (now 5.12) `multiformatMessage` object: `"text"` property can now contain embedded links (#471) (#636)
* 3.13 (now 5.13) `sarifLog` object: added `"guid"` property (#483) (#641)
* 3.14 (now 5.14) `run` object: added `"bytes"` as a value for the `columnKind` property (#466) (#740)
* 3.23 (now 5.23) `artefact` object: added `"scannedFile"` as a value for the `role` property (#459) (#642)
* 3.35 (now 5.35) `suppression` object: added `"justificationType"` property (#574) (#672)

* 3.38 (now 5.38) `threadflowlocation` object: added new values to `"kinds`":
  * `"catch"` for catching an exception (#735) (#756)
  * `"expose"`: for exposure of a secret across a trust boundary (e.g. password written to a logfile or an uninitialized stack copied from kernel back to user space) (#530) (#671)
  * `"longjmp"` for calls to `longjmp` that rewind the program counter/stack to the location of a previous `setjmp` call (#735) (#756)
  * `"sensitive"`: for a value that is known to be secret e.g. a password or a private key (#530) (#671)
  * `"setjmp"` for calls to `setjmp` (#735) (#756)
  * `"throw"` for throwing an exception (#735) (#756)</mark>
  * `"uninitialized"`: for uninitialized memory (#530) (#671)
  * `"unwind"` for unwinding stack frame(s) during exception-handling (#735) (#756)

* 3.58 (now 5.58) `notification` object: added `"relatedLocations"` property (#491) (#643)

* Appendix J (now Appendix 9): **Sample `"sourceLanguage"` Values**: added:
  * `"algol68"` (#751) (#754)
  * `"assembler"` (#608) (#748)
  * `"sarif"` (#654) (#690)
  * `"systemverilog"` (#687) (#688)
  * `"zig"` (#746) (#749)

* Section 7: **Safety, Security and Data Protection**: new section (#732) (#738)

# Other changes

* The SARIF specification is now maintained as a collection of Markdown files, rather than a Word document (#599) (#633)
* Fixed the JSON Example for logicalLocation/kind (#670) (#673)
* Fixed the Comprehensible Example (#719) (#742)
* Fix typo in XML example of logical locations (#669) (#675)
* Fixed errors in the algorithm for calculating `result.level` (#470) (#758)
