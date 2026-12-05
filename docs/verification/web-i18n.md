[English](#english) | [简体中文](#chinese)

<a id="english"></a>

# Lightweight Frontend: Three-Language Switching Verification

Verification date: 2026-11-02. Branch: codex/web.

## Features

- The upper-right page selector supports Simplified Chinese, Traditional Chinese, and English. Login, seat selection, order-detail, and confirmation dialogs also provide language switching.
- Navigation, form labels, placeholders, empty results, order states, tickets, order history, and frontend errors update with the selected language.
- Dates use Chinese or English formatting while representing the same instant in Asia/Shanghai. Currency remains CNY; there is no exchange-rate conversion.
- English counts use singular/plural forms, such as 1 event, 2 sessions, and 2 tickets.
- The browser stores only the ticketing.language preference. Login tokens remain in page memory and are not written to browser storage.
- Disabled storage or an invalid preference falls back safely to Simplified Chinese; switching still works in the current page.
- Switching does not submit business actions or clear selected seats, form fields, or refund reasons.
- Event names, venues, descriptions, usernames, and user input retain their database/user text rather than being translated automatically.

## Automated tests

- All 15 Node frontend tests passed, covering dictionary completeness, registration of interface source text, placeholders, persisted preferences, storage failures, dates, pluralization, and error translation, alongside existing amount/idempotency tests.
- All 57 Docker/PostgreSQL integration tests passed, including language-asset accessibility and existing transaction, authentication, and authorization regression coverage.
- JavaScript syntax checks and git diff --check passed.

Logs: [frontend tests](web-i18n-js-tests.txt) and [API regression](web-i18n-api-tests.txt).

## Actual browser checks

1. Switched the Simplified Chinese home page to English; English persisted after refresh.
2. Switched to Traditional Chinese; navigation, session dates, and seat-selection hints updated together.
3. Selected A1 in Traditional Chinese, then switched to English within the seat-selection dialog. A1 remained selected and the amount stayed ¥100.00.
4. Verified the English login error. Switching the login dialog to Traditional Chinese updated the error without clearing form input.
5. Logged in with an existing local demo account. Cancelled/refunded orders displayed in English or Traditional Chinese; tickets and history states were translated correctly.
6. Checked English layouts at narrow width 320 and desktop width 1280 without horizontal overflow, then restored the normal window size.
7. Explicitly logged out the verification account. This round created no new purchase orders and did not change the database schema.
8. Restored the page to Simplified Chinese. Users can switch languages and retain their own preference.

![English page preview](web-i18n-en.jpg)

Reproduce the checks:

```bash
node --test tests/js/web.test.mjs tests/js/i18n.test.mjs
docker compose run --rm --build tests
```

---

<a id="chinese"></a>

[English](#english) | 简体中文

# 轻量前端三语切换验证

验证日期：2026-11-02。分支：codex/web。

## 功能

- 页面右上角支持简体中文、繁體中文、English；登录、选座、订单详情与操作确认弹窗内也可切换。
- 导航、表单标签、占位提示、无结果状态、订单状态、电子票、订单历史和前端错误提示随语言更新。
- 日期按中文或英文格式显示，真实时刻仍使用 Asia/Shanghai；币种保持人民币，不进行汇率转换。
- 英文数量区分单复数，如 1 event、2 sessions、2 tickets。
- 浏览器仅保存 ticketing.language 语言偏好。登录令牌仍只保存在页面内存，不写入浏览器存储。
- 存储禁用或偏好值无效时安全退回简体；当前页面仍可正常切换。
- 切换不提交业务操作，也不清空已选座位、表单输入或退款原因。
- 活动名称、场馆、描述、用户名及用户输入保持数据库或用户原文，不进行自动翻译。

## 自动化测试

- 15 项 Node 前端测试通过，涵盖词典完整性、全部界面原文登记、占位符、语言持久化、存储失败、日期、单复数和错误翻译，另保留金额与请求幂等测试。
- 57 项 Docker/PostgreSQL 集成测试通过，包含三语资源可访问性，以及既有交易、认证和权限回归。
- JavaScript 语法检查与 git diff --check 通过。

日志：[前端测试](web-i18n-js-tests.txt)、[API 回归](web-i18n-api-tests.txt)。

## 浏览器实测

1. 简体首页切换 English，刷新后仍保持 English。
2. 切换繁体，导航、场次日期、选座提示同步显示繁体。
3. 繁体选择 A1 后，在选座弹窗切换英文，A1 仍被选中，金额保持 ¥100.00。
4. 英文登录失败提示正确；在登录弹窗切换繁体后错误提示更新，表单内容未清空。
5. 使用既有本地演示账号登录，取消及退款订单以英文或繁体显示；电子票与历史状态翻译正确。
6. 英文 320 窄屏与桌面 1280 布局检查通过，无横向溢出；测试后恢复正常窗口尺寸。
7. 验证账号主动退出；本轮没有新增购票订单，也未改变数据库结构。
8. 页面最终恢复简体，用户可以自行切换并记住自己的选择。

![English 页面预览](web-i18n-en.jpg)

复现：

```bash
node --test tests/js/web.test.mjs tests/js/i18n.test.mjs
docker compose run --rm --build tests
```
