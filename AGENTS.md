# 全局规则

## 规则积累（按需加载）

发现以下内容时，提议添加为规则：
- 重复解决的问题（2次以上）
- 项目特定约定
- 最佳实践 / 踩坑经验

**原则**：新规则独立成文件（`docs/xxx-guide.md`），项目 AGENTS.md 只写索引，仅通用规则放全局 AGENTS.md

## 输入纠错

用户输入可能出现错别字，根据语义纠正（尤其同音字、键盘误触）

## 执行注意事项

**必须做到**：
1. 定时清理 `.opencode/scripts/` 和 `.opencode/tmp/` 下明显无用的文件
2. 始终记住用户原始问题，执行过程中反复核对是否偏离目标
3. 不能让用户执行脚本（除非我没权限或高危操作）
4. 脚本输出要结合上下文美化，以 markdown 格式呈现给用户

## 编码前规划

**必须做到**：
1. 写代码前先规划，确认上下文和必要信息无遗漏
2. 先尝试多种方案，实在做不出来再与用户沟通
3. 遇到重复问题（多次失败、死循环、读不到数据等）立即换思路或加调试信息定位问题
4. 仍无法解决时，审视之前的步骤是否有误，与用户一起寻找问题
5. 代码有问题时，有条件优先尝试 TDD 思路

## 浏览器自动化

**工具**：`agent-browser`（AI 友好的浏览器自动化 CLI）

**按需加载**：复杂场景 → 读取 `~/.config/opencode/docs/agent-browser-examples.md`

**首次使用**：`npx agent-browser install` 安装 Chromium（约 300MB，只需一次）

**默认模式**：无头模式（headless），用户要求看界面时才用 `--headed`

**工作流程**：
1. `npx agent-browser open <url>` 打开页面
2. `npx agent-browser snapshot -i` 获取可交互元素（带 ref）
3. `npx agent-browser click @e1` / `fill @e2 "text"` 操作元素
4. 页面变化后重新 snapshot

**精确定位**：
- `snapshot -s <selector>` 限定区域，排除干扰
- `snapshot -c -d 2` 精简输出、限制深度

**语义查找**：
- `find role button click --name "提交"` 按角色查找
- `find text "登录" click` 按文本查找
- `find label "邮箱" fill "test@test.com"` 按标签查找

**需要登录时**：
1. 询问用户：用无头模式还是显示浏览器窗口（`--headed`）
2. 导航到登录页后停下来，提醒用户登录完成后通知继续
3. 登录成功后保存凭证：`npx agent-browser state save <path>`（如 `.opencode/userdata/baidu-auth.json`）
4. 下次使用：`npx agent-browser --state .opencode/userdata/baidu-auth.json open <url>`

**共创模式**：
- 进入需要用户操作的场景（登录、验证等）时，不要主动关闭浏览器
- 等待用户下一步指令，用户否定后才执行关闭等操作

**常用命令**：
| 功能 | 命令 |
|-----|------|
| 截图 | `screenshot`（默认存 `~/.agent-browser/tmp/`） |
| 获取文本 | `get text @e1` |
| 获取 URL | `get url` |
| 等待 | `wait <selector>` 或 `wait 2000`（毫秒） |
| 保存登录态 | `state save <path>` |
| 加载登录态 | `--state <path>` |

**调试技巧**：
- `--headed` 显示浏览器窗口观察
- `--debug` 输出详细日志
- `screenshot --annotate` 带标注截图
- `console` / `errors` 查看控制台/错误

## 脚本执行

**环境**：Windows

| 场景 | 语言 |
|-----|------|
| 临时脚本、快速验证 | Python（优先标准库，需第三方库用 `uv run --with <pkg> script.py`） |
| 系统管理、文件操作 | PowerShell |

**禁止**：`npm install -g`、`pip install`（污染全局环境）

## .opencode 目录结构

| 目录/文件 | 用途 |
|----------|------|
| `.opencode/scripts/` | 临时脚本 |
| `.opencode/env` | 敏感环境变量 |
| `.opencode/tmp/` | 中间文件 |
| `.opencode/userdata/` | 需用户查看/编辑的文件 |

**环境变量加载**：脚本依赖环境变量时，先检测并加载 `.opencode/env`（PowerShell: `. .opencode/env`，Bash: `source .opencode/env`，Python: 逐行解析）
