This page is not an endorsement of any of the following

# Known Producers of SARIF

- [ARM Template Best Practice Analyzer](https://github.com/Azure/template-analyzer) is an ARM template validator that scans ARM templates to ensure security and best practice checks are being followed before deployment.
- [AWS CloudFormation Linter](https://github.com/aws-cloudformation/cfn-lint) is a tool that validates AWS CloudFormation yaml/json templates against the AWS CloudFormation Resource Specification and performs additional checks.
- [BinSkim](https://github.com/microsoft/binskim) is a binary-level security checker that validates Window, Mac and *nix binaries.
- [Brakeman](https://github.com/presidentbeef/brakeman/) is a static analysis tool which checks Ruby on Rails applications for security vulnerabilities.
- [Checkstyle](https://github.com/checkstyle/checkstyle) is a Java style guidelines checking.
- [Checkov](https://github.com/bridgecrewio/checkov/) is a static code analysis tool for infrastructure-as-code.
- [Clang Analyzer](https://clang-analyzer.llvm.org/), the LLVM C/C++ checker, has [added SARIF export](https://github.com/llvm-mirror/clang/commit/962c092aae53360ab4d5b1adac78963694b5963f).
- [CodeQL](https://github.com/github/codeql) is a multilanguage, intraprocedural checker with a large rule set.
- [CodeSonar](https://codesecure.com/our-products/codesonar/) is a static analysis tool which identifies programming bugs that can result in system crashes, memory corruption, leaks, data races, and security vulnerabilities.
- [CredScan](https://secdevtools.azurewebsites.net/helpcredscan.html) is a file scanner that detects plaintext secrets.
- [csdiff](https://github.com/csutils/csdiff) contains utilities for processing results of static analyzers, dynamic analyzers, and formal verification tools.
- [DartAnalyzer](https://github.com/dart-lang/sdk/tree/master/pkg/analyzer_cli#dartanalyzer) is a dart/flutter analyzer.
- [Detekt](https://github.com/detekt/detekt) is a static code analysis tool for the Kotlin programming language.
- [DevSkim](https://github.com/microsoft/devskim) is a set of IDE checkers and language analyzers that provide inline security analysis.
- [Electronegativity](https://github.com/doyensec/electronegativity) is a tool to identify misconfigurations and security anti-patterns in Electron-based applications.
- [Flawfinder](https://github.com/david-a-wheeler/flawfinder) is a C/C++ source code security checker.
- [FortifyVulnerabilityExporter](https://github.com/fortify/FortifyVulnerabilityExporter#github-configuration) allows exporting vulnerabilities from Fortify on Demand and Fortify Software Security Center to third-party products and output formats.
- [GCC](https://gcc.gnu.org/), the GNU Compiler Collection, can emit its diagnostics in SARIF format [from GCC 13 onwards](https://gcc.gnu.org/wiki/SARIF#GCC_as_a_SARIF_producer), and from GCC 15 onwards has a shared library ([libgdiagnostics](https://gcc.gnu.org/wiki/libgdiagnostics)) which can emit SARIF.
- [GitHub CodeQL](https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql)
- [GoSec](https://github.com/securego/gosec) is a GoLang security checker.
- [Kubesec](https://github.com/controlplaneio/kubesec), backed by ControlPlane.io provides Security risk analysis for Kubernetes resources.
- [Mayhem](https://app.mayhem.security) is an application security platform for identifying defects in software.
- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) is is an automated, all-in-one mobile application (Android/iOS/Windows) pen-testing, malware analysis and security assessment framework capable of performing static and dynamic analysis.
- [NodeJSScan](https://github.com/ajinabraham/nodejsscan) is a Static security code scanner (SAST) for Node.js applications.
- [Psalm](https://github.com/vimeo/psalm) is an open source tool for finding security vulnerabilities in PHP.
- [PMD](https://github.com/pmd/pmd/issues/2953) is a multilanguage source code analyzer.
- [PSScriptAnalyzer](https://github.com/PowerShell/PSScriptAnalyzer) is a static code checker for PowerShell modules and scripts
- [PREfast](https://docs.microsoft.com/cpp/build/reference/analyze-code-analysis?view=msvc-160) is the C/C++ correctness checker behind the Microsoft compiler /analyze switch.
- [Roslyn](https://github.com/dotnet/roslyn-analyzers) is a platform for analyzing and rewriting C#/VB.NET code.
- [SARIF Pattern Matcher](https://github.com/microsoft/sarif-pattern-matcher) is a security-focused pattern matcher that detects (and in some cases authenticates) plaintext secrets, sensitive data, etc.
- [Security Code Scan](https://github.com/security-code-scan/security-code-scan) is a Vulnerability Patterns Detector for C# and VB.NET.
- [Semgrep](https://github.com/returntocorp/semgrep), sponsored by [R2C](https://r2c.dev/), supports a [variety of languages](https://semgrep.dev/docs/status/).
- [Sobelow](https://github.com/nccgroup/sobelow) is the security-focused static analyzer for the Elixir Phoenix Framework.
- [SpotBugs](https://github.com/spotbugs/spotbugs) is a Java code checker.
- [TerraScan](https://github.com/accurics/terrascan) is a static code analysis tool for infrastructure-as-code.
- [TFSec](https://github.com/tfsec/tfsec) uses static analysis of your terraform templates to spot potential security issues.
- [Trivy](https://github.com/aquasecurity/trivy) is a vulnerability scanner for containers and other artifacts.
- [Upgrade Assistant](https://github.com/dotnet/upgrade-assistant) is a project that enables automation of common tasks related to upgrading .NET Framework projects to the latest versions of .NET.
- [verilator](https://www.veripool.org/verilator/) (Linter for SuperVerilog as specified in IEEE 1800-2017) offers SARIF as
  report format

# Known Consumers of SARIF
- [csdiff](https://github.com/csutils/csdiff) contains utilities for processing results of static analyzers, dynamic analyzers, and formal verification tools.
- [Fortify SSC Parser](https://github.com/fortify-ps/fortify-ssc-parser-sarif) is a plugin allowing import of SARIF files into [Fortify Application Security](https://www.microfocus.com/en-us/solutions/application-security)
- GCC 15 onwards ships with a utility called [sarif-replay](https://gcc.gnu.org/wiki/libgdiagnostics) which can replay results in .sarif files to stderr as if they were GCC diagnostics
- [GitHub Advanced Security code scanning](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/sarif-support-for-code-scanning)
- [React component](https://www.sarif.info/#viewersSection)
- [sfer.nvim](https://github.com/fguisso/sfer.nvim) is a lightweight Neovim plugin designed to visualize SARIF files directly within the editor
- [Visual Studio extension](https://www.sarif.info/#viewersSection)
- [VS Code extension](https://www.sarif.info/#viewersSection)
- [Warnings plugin for Jenkins](https://plugins.jenkins.io/warnings-ng/)



