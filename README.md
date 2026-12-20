# Anthropic Exclusion License (AEL) 1.0

[English](README.md) | [Chinese](README.zh-CN.md)

AEL is a source-available license that denies permission to Anthropic PBC and
certain persons and entities related to Anthropic. The exclusion covers every
use of the licensed software, not only uses related to artificial intelligence
or machine learning.

AEL is not an open source license and has not been approved by the Open Source
Initiative.

## Repository layout

| File | Description |
| --- | --- |
| [`AEL-1.0.md`](AEL-1.0.md) | Official English license text. Authoritative version. |
| [`translations/zh-CN/AEL-1.0.md`](translations/zh-CN/AEL-1.0.md) | Chinese reference translation. Not authoritative. |
| [`LICENSE.md`](LICENSE.md) | License for the AEL license texts in this repository. Not the AEL itself. |
| [`README.md`](README.md) | English documentation. |
| [`README.zh-CN.md`](README.zh-CN.md) | Chinese documentation. |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history. |

## The AEL

The Anthropic Exclusion License (AEL) is a custom source-available license. It
grants broad permission to use, modify, and distribute the licensed software to
everyone except Anthropic PBC and certain related persons and entities.

The exclusion is deliberate and entity-wide. It applies to Anthropic PBC, its
affiliates, their current and former personnel, entities controlled by those
personnel, and persons acting on their behalf. See the definition of "Excluded
Party" in Section 12 of [`AEL-1.0.md`](AEL-1.0.md).

No Excluded Party may use the Software for any purpose. No licensee may provide
the Software to an Excluded Party, use it for their benefit, or assist them in
doing so. The exclusion is not limited to model training or other AI-related
activity.

## How to apply AEL to your software

1. Copy [`AEL-1.0.md`](AEL-1.0.md) into your repository as `LICENSE` or
   `LICENSE.md`. The license is generic; the "Licensor" is the party making the
   software available under it.
2. Include your copyright notices in the source files and in copies of the
   software.
3. Add a header to source files if appropriate, for example:

   ```text
   Copyright (c) 2026 Your Name
   Licensed under the Anthropic Exclusion License (AEL) 1.0. See LICENSE.
   ```

   SPDX has no identifier for AEL 1.0. Do not use
   `SPDX-License-Identifier: AEL-1.0`; tools will treat it as an unknown
   license.
4. Exceptions to Section 3 are effective only if granted in a written
   instrument signed by the Licensor.

## Important notes

- Do not describe software licensed under AEL as open source. AEL does not meet
  the Open Source Definition: it discriminates against a specific group of
  persons and entities (item 5) and against fields of endeavor (item 6).
- The enforceability of a person-based exclusion depends on applicable law.
  This repository does not provide legal advice; consult a qualified lawyer
  before relying on AEL in a commercial or high-stakes context.
- A license is not an access control. If software is publicly hosted, AEL does
  not by itself prevent viewing, downloading, or scraping. Consider access
  controls, `robots.txt`, `noai` and `noimageai` metadata, private repositories,
  and contractual terms as additional measures.
- Check compatibility with third-party code and licenses before combining them
  with AEL-licensed software.
- If you modify an AEL text, you must remove the AEL name and URL under the
  terms of [`LICENSE.md`](LICENSE.md). Modified texts are not official AEL texts.

## Versioning

License versions use the form AEL-<major>.<minor>. The current version is
AEL 1.0. Release tags use the form v<major>.<minor>.

## Licensing of this repository

The AEL license texts in this repository are made available under the terms of
[`LICENSE.md`](LICENSE.md). AEL itself is the license that you may apply to your
software. The authoritative English text is [`AEL-1.0.md`](AEL-1.0.md).

This repository is not affiliated with, sponsored by, or endorsed by Anthropic
PBC. "Anthropic" is used only to identify the excluded parties.
