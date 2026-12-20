# Anthropic Exclusion License (AEL) 1.0

![License](https://img.shields.io/badge/license-AEL%201.0-source--available-orange)
![OSI approved](https://img.shields.io/badge/OSI%20approved-no-red)

> A source-available license that permits use, modification, and distribution **except** by Anthropic PBC and its related persons and entities. It is **not** an OSI-approved open source license.

本仓库包含一份自定义的 **source-available（源码可用）** 许可证，允许他人自由使用、修改和分发软件，但明确禁止 **Anthropic PBC 及其关联人员/实体** 使用。

> **这不是开源许可证。** 按 [Open Source Definition](https://opensource.org/osd) 第 5、6 条，许可证不得歧视特定个人、群体或领域。本许可证的排除条款不符合该定义。请在项目元数据、README 和宣传中如实标注为 **source-available**，不要称为 OSI 开源许可证。
>
> 本项目与 Anthropic PBC 无任何关联，也未获得其认可。许可证中使用 “Anthropic” 仅用于识别被排除的主体。

## 许可证做了什么

| 行为 | 是否允许 |
|---|---|
| 使用、复制、修改、合并、发布、分发软件 | ✅ 允许（须遵守许可证条件） |
| 商业使用、出售、再许可 | ✅ 允许（须遵守许可证条件） |
| 用作个人、公司或研究项目 | ✅ 允许（非 Anthropic 关联人） |
| 向 Anthropic 关联人提供、分发或再许可软件 | ❌ 禁止 |
| 为 Anthropic 关联人的利益或代表其使用软件 | ❌ 禁止 |
| 为 Anthropic 关联人训练、微调、评估或开发 AI/ML 模型 | ❌ 禁止 |
| Anthropic 关联人直接或间接使用软件 | ❌ 禁止 |
| 协助或便利上述禁止行为 | ❌ 禁止 |
| 删除版权声明或本许可证文本 | ❌ 禁止 |

“**Anthropic 关联人**”包括：Anthropic PBC 及其关联实体；其现任及前任员工、高管、董事、合伙人、成员、承包商、顾问、代理人、代表；由上述个人控制超过 50% 的实体；以及代表上述主体或受其指示的个人和实体。完整定义见 [LICENSE](LICENSE) 第 1.2 条。

## 仓库文件

| 文件 | 说明 |
|---|---|
| [LICENSE](LICENSE) | 英文法律文本（主版本），AEL 1.0 |
| [LICENSE.zh-CN.md](LICENSE.zh-CN.md) | 中文参考译文；与英文版冲突时以英文版为准 |
| `README.md` | 本说明 |

## 如何使用

1. 将 [LICENSE](LICENSE) 复制到你的项目根目录。
2. 如你是新的著作权人，请把 `LICENSE` 第 2 行的 `wenhao (epiloguess)` 替换为你自己的名称或 ID，并同步修改中文译文。
3. 建议在每个源代码文件顶部加入简短声明（注意：**SPDX 没有 AEL-1.0 这个标识符**，不要写 `SPDX-License-Identifier: AEL-1.0`，否则工具会把文件标记为未知许可证）：

   ```text
   Copyright (c) 2026 Your Name
   Licensed under the Anthropic Exclusion License (AEL) 1.0. See LICENSE.
   ```

4. 分发时保留 `LICENSE`、版权声明和本许可证文本；修改文件时需注明修改及日期。
5. 如需给 Anthropic 关联人授予例外，必须由著作权人以书面形式签署；其他任何人无权授予例外。

## 法律与合规提示

- **不是法律意见。** 本仓库提供的是许可证文本模板，不构成律师意见。正式发布或商用前，建议咨询熟悉开源许可、知识产权和合同法（尤其是你所在司法管辖区）的律师。
- **可执行性因法域而异。** 基于身份或隶属关系排除使用者的条款，在不同司法管辖区可能面临效力争议。本许可证第 8.1 条约定：若第 3 条被认定无效，则第 2 条授权视为无效；但法院是否支持仍不确定。
- **范围较广。** 定义涵盖现任及前任员工、承包商、顾问及关联实体，可能超出你的本意。你可以按实际需要缩小定义（例如删除 “former/前任”），但须同步修改中英文文本。
- **无法技术性阻止访问。** 许可证是法律文本，不是访问控制。公开仓库中的代码仍可能被查看、下载或抓取。如果目标是阻止 Anthropic 使用代码训练模型，还需要考虑访问控制、`robots.txt`、`noai`/`noimageai` 元标签、私有仓库、API 合同和站点条款等补充手段。许可证只能作为事后主张权利的依据。
- **许可证兼容性。** 如果项目并入 GPL、Apache-2.0、MPL 等第三方代码，需要逐一审查其与 AEL 1.0 的兼容性；未经审查混用可能导致许可义务冲突。
- **贡献者与多人著作权。** 如果项目有多位贡献者，确保他们同意以 AEL 1.0 发布；否则著作权归属和授权可能产生争议。

## 常见问题

**这是开源许可证吗？**  
不是。它是 source-available 自定义许可证，不符合 OSI 的 Open Source Definition。

**我可以把它用在自己的项目里吗？**  
可以。复制 `LICENSE` 并把著作权人改成你自己即可；但请如实说明它不是开源许可证。

**我能禁止 Anthropic 使用我的软件吗？**  
可以按本许可证文本尝试，但注意其法律效力取决于司法管辖区和具体执行情况，且需要你实际拥有相关著作权。

**如果我是 Anthropic 员工，能使用这个软件吗？**  
按本许可证的定义，不能；如需例外，须取得著作权人的书面授权。

**为什么不用 MIT / Apache-2.0 / GPL？**  
这些标准开源许可证都不允许针对特定公司或人员身份排除使用者。若坚持该限制，就只能使用 source-available 许可证或自定义许可证。

**如果我想让项目真正开源，该怎么办？**  
使用 MIT、BSD、Apache-2.0、MPL-2.0 等 OSI 认可许可证，并删除针对特定主体的排除条款。

## License

本仓库以 **Anthropic Exclusion License (AEL) 1.0** 发布。请阅读完整的 [LICENSE](LICENSE) 文本；中文译文见 [LICENSE.zh-CN.md](LICENSE.zh-CN.md)（仅供参考）。

---

Copyright (c) 2026 wenhao (epiloguess). All rights reserved.
