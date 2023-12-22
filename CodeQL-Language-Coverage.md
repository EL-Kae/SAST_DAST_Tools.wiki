Below is a table showing which programming languages are covered by Github's CodeQL tool and which integrations are currently being worked on. Github uses CodeQL to scan source code for security vulnerabilities. CodeQL at the moment only supports: C, C++, C#, GO, Java, JavaScript and Python natively. However with the help of plugins we can use CodeQL to scan for PHP, Ruby, android and iOS source code. Lastly HTML and Typescript are also covered by CodeQL, they fall under the umbrella of the Javascript ecosystem. 

Column 1, the list of "Programming Languages” we use, is pulled from Github, from our repository page. Go [here](https://github.com/orgs/VICEMedia/repositories) and click on the dropdown “Language” to get this list.

Column 2, lists the SAST tool that can cover the programming language. This is based on GitHub's official documentation on CodeQL and plugins.
[Here](https://help.semmle.com/QL/ql-support/language-support/) is documentation on what CodeQL supports natively.

Column 3, is the status of the plugin integration.

| Programming Language | Tool                                                                            | Integration Status    |
| :------------------- | :-----------------------------------------------------------------------------: | :-----------------:   |
| C++                  | [CodeQL](https://help.semmle.com/QL/ql-support/language-support/)               | Natively Supported ✅ |
| CoffeeScript         | [CoffeeLint](https://coffeelint.github.io/)                                     | Not Planned           |
| CSS                  | [CodeQL](https://help.semmle.com/QL/ql-support/language-support/)               | Natively Supported ✅ |
| Dockerfile           | [KICS](https://github.com/marketplace/actions/kics-github-action)               | Integration Done ✅   | 
| EJS                  | [CodeQL](https://github.com/github/codeql/pull/6403)                            | Natively Supported ✅ |
| Go                   | [CodeQL](https://help.semmle.com/QL/ql-support/language-support/)               | Natively Supported ✅ |
| HCL                  | [KICS](https://github.com/marketplace/actions/kics-github-action)               | Integration Done ✅   |
| HTML                 | [CodeQL](https://help.semmle.com/QL/ql-support/language-support/)               | Natively Supported ✅ |
| Java                 | [CodeQL](https://help.semmle.com/QL/ql-support/language-support/)               | Natively Supported ✅ |
| JavaScript           | [CodeQL](https://help.semmle.com/QL/ql-support/language-support/)               | Natively Supported ✅ |
| Kotlin               | [Mobsf](https://github.com/marketplace/actions/mobsfscan)                       | Integration Done ✅   |
| Objective-C          | [Mobsf](https://github.com/marketplace/actions/mobsfscan)                       | Integration Done ✅   |
| PHP                  | [Semgrep](https://github.com/marketplace/actions/semgrep-action)                | Integration Done ✅   |
| PL/SQL               | [PMD](https://pmd.github.io/latest/pmd_userdocs_report_formats.html)            | Not Planned           |
| Powershell           | [PSScriptAnalyzer](https://github.com/marketplace/actions/run-psscriptanalyzer) | Not Planned           |
| Python               | [CodeQL](https://help.semmle.com/QL/ql-support/language-support/)               | Natively Supported ✅ |
| RAML                 | [CodeQL](https://help.semmle.com/QL/ql-support/language-support/)               | Natively Supported ✅ |
| Ruby                 | [CodeQL](https://help.semmle.com/QL/ql-support/language-support/)               | Natively Supported ✅ |
| Rust                 | [Clippy](https://crates.io/crates/clippy-sarif)                                 | Not Planned           |
| Shell                | [Semgrep](https://github.com/marketplace/actions/semgrep-action)                | Integration Done ✅   |
| Swift                | [Mobsf](https://github.com/marketplace/actions/mobsfscan)                       | Integration Done ✅   |
| Typescript           | [CodeQL](https://help.semmle.com/QL/ql-support/language-support/)               | Natively Supported ✅ |
| VCL                  | [KICS](https://github.com/marketplace/actions/kics-github-action)               | Integration Done ✅   |
| Vue                  | [CodeQL](https://help.semmle.com/QL/ql-support/language-support/)               | Natively Supported ✅ |
