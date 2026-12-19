# License Audit: swe311-lab01

**Author:** Adewale Oluwafemi Chibuike
**Course:** SWE 311, Lab Exercise 1.1
**Date:** 19 December 2026

## 1. Dependency License Summary

Command used: `npx license-checker --summary`

| License | Package Count |
|---|---|
| MIT | 69 |
| ISC | 4 |
| Apache-2.0 | 2 |
| BSD-3-Clause | 1 |
| **Total** | **76** |

**Notes**

- The total of 76 includes the project itself (`swe311-lab01@1.0.0`, licensed Apache-2.0). The number of installed dependencies is therefore 75, which matches the output of `npm install` ("added 75 packages").
- The two Apache-2.0 entries are `long` (a transitive dependency of `mysql2`) and this project.
- The four ISC packages are `inherits`, `once`, `setprototypeof` and `wrappy`. The one BSD-3-Clause package is `qs`.
- **Direct dependencies:** `express@5.3.0` (MIT), `lodash@4.18.1` (MIT), `mysql2@3.27.0` (MIT).
- No copyleft (GPL, LGPL, AGPL, MPL) licenses were found anywhere in the dependency tree.
- The full per-package output is saved in `licenses.csv` in this repository.

## 2. Compatibility Analysis

**Scenario:** The organization plans to release a proprietary commercial product that incorporates these libraries, and later decides to integrate an AGPL-3.0 library.

### Part A: Proprietary product with the current dependencies

All 75 dependencies use permissive licenses (MIT, ISC, BSD-3-Clause, Apache-2.0). Permissive licenses allow the code to be used in proprietary, closed-source software and sold commercially. The obligations are light:

- Keep the original copyright and license notices (MIT, ISC, BSD-3-Clause, Apache-2.0).
- BSD-3-Clause additionally forbids using the authors' names to endorse the product without permission.
- Apache-2.0 requires that any `NOTICE` file text from the dependency is carried forward, and that changes to Apache-licensed files are marked as changed.
- Apache-2.0 includes an explicit patent grant from contributors, which MIT, ISC and BSD do not give.

Conclusion: the product can stay proprietary. Compliance is a matter of shipping the notices (for example, a third-party notices file with the product).

### Part B: Later integrating an AGPL-3.0 library

**Legal consequences**

- AGPL-3.0 is strong copyleft. If the product is combined with an AGPL library into a single work, the whole combined work must be offered under AGPL-3.0, including its source code. It can no longer be kept proprietary.
- The AGPL network clause (Section 13) closes the SaaS loophole. Even if the company never distributes the software and only hosts it, anyone who interacts with it over the network has the right to request the complete corresponding source.
- Permissive code (MIT, ISC, BSD, Apache-2.0) can legally be included in an AGPL work, so the existing dependencies do not block the change. The reverse is not possible: AGPL code cannot be absorbed into a proprietary product.
- Distributing the product while ignoring these terms is a license violation. The license terminates and the company risks claims for copyright infringement.

**Architectural consequences and options**

1. **Replace the library** with a permissively licensed alternative. This is the safest option.
2. **Isolate it as a separate service** that communicates with the product only over a network API or a separate process. This can keep the proprietary code outside the AGPL work, but where the "combined work" boundary lies is a legal gray area (tight coupling, shared data structures and linking all weaken the argument). Legal advice is needed.
3. **Buy a commercial license.** Many AGPL projects are dual-licensed and sell a proprietary license to the copyright holder's customers.
4. **Release the whole product under AGPL-3.0.** This is compliant but gives up proprietary status.

**Business consequences**

- Competitors could legally take the published source, modify it and host a competing service.
- Many enterprise customers and corporate policies ban AGPL software, which can reduce sales.
- Compliance costs rise: license tracking in CI, source-offer mechanisms for network users, and legal review for each new dependency.

## 3. License Compatibility Matrix

Reading guide: can code under the license in the **row** be included in a project released under the license in the **column**?

| Code under ↓ / Project under → | MIT | Apache-2.0 | GPLv3 | AGPLv3 |
|---|---|---|---|---|
| **MIT** | Yes | Yes | Yes | Yes |
| **Apache-2.0** | Yes (Apache terms and notices must still be honored) | Yes | Yes | Yes |
| **GPLv3** | No (project must become GPLv3) | No (project must become GPLv3) | Yes | Yes (GPLv3 Section 13 allows combining with AGPLv3) |
| **AGPLv3** | No (project must become AGPLv3) | No (project must become AGPLv3) | Yes, but the combined work carries AGPL's network terms | Yes |

**Notes**

- Permissive licenses flow into stricter licenses, but not the other way. Copyleft code forces the surrounding project to adopt its license.
- Apache-2.0 adds an explicit patent grant and patent-retaliation clause that MIT lacks.
- Apache-2.0 is compatible with GPLv3 and AGPLv3, but not with GPLv2-only.
- This matrix is a simplified study aid, not legal advice.

## 4. Repository

**URL:** https://github.com/adewale-cr/swe311-lab01

Repository contents added for this lab:

- `LICENSE`: full Apache-2.0 text
- `NOTICE`: project copyright and third-party notice
- `index.js`: source file with SPDX header on line 1
- `licenses.csv`: full dependency license export
- `LICENSE_AUDIT.md`: this report

**SPDX verification.** Every source file starts with:

```js
// SPDX-License-Identifier: Apache-2.0
```

Verified with the following PowerShell command, which lists any `.js` file (excluding `node_modules`) that is missing the header:

```powershell
Get-ChildItem -Recurse -Filter *.js | Where-Object { $_.FullName -notmatch 'node_modules' } | Where-Object { -not (Select-String -Path $_.FullName -Pattern 'SPDX-License-Identifier' -Quiet) }
```

Result: no output, meaning no files are missing the header.
