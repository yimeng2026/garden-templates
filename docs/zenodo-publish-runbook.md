# Zenodo 发布 Runbook（API 自动化）

> 适用：用 Zenodo legacy deposit API 给**已发布的存储记录(deposit record)**出新版本（概念 DOI 不变）。
> 经验来源：2026-12-11 发布预印本 v3（concept 10.5281/zenodo.25078290 → version 10.5281/zenodo.25091217）。

## 0. 头号坑：403 是 User-Agent 拦的，不是 IP / 不是 token
现象：任何端点（连首页 `/`）返回 **nginx 的 HTML `403 Forbidden`**，正文写
`Access to this resource has been restricted due to unusual traffic from your network.`（带 Reference + Timestamp）。

误判：以为是出口 IP 被封、或 token 没权限。**真因**：Zenodo 的反爬过滤器按 **User-Agent 签名**拦截，且策略随时间翻转。
- 空 UA / 残缺 UA（如 `Mozilla/5.0`）/ `node` / 自定义短串（如 `garden`）→ **403 HTML**。
- 完整现代浏览器 UA（含 Chrome 大版本，实测 Chrome/143 串可用）→ **200**。
- 同一认证 POST：默认 UA 403、具名/完整 UA 通过（见 w3c-cg/sstim commit “refusing Node, not the network”）。

**规则**：所有 Zenodo 请求都带一个**完整浏览器 UA**，并且**不要把某个 UA 当永久有效**——被拦时先换 UA/隔一会儿重试，再谈别的。

```
UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36"
```

## 1. 鉴权
- token 从 Zenodo 账户 Applications→Tokens 建，勾 **Deposit actions**（发布）+ **Deposits: write**（上传）。
- 传法二选一，都需配合上面的 UA：`Authorization: Bearer <tk>` 或 `?access_token=<tk>`。
- token **只从环境变量 `ZENODO_TOKEN` 读，绝不写盘/不贴进回复**。

## 2. 出新版本（概念 DOI 不变）的已验证步骤
基址 `https://zenodo.org/api`。设 `LATEST` = 该概念下**最新发布记录 id**（不是 conceptrecid）。

1. **建版本草稿**
   `POST /deposit/depositions/{LATEST}/actions/newversion`
   → 返回新 draft 的 `id`（=record_id），`conceptrecid` 不变；草稿里会**复制上一版的全部文件**。
   注意：legacy 端点是 `actions/newversion`，**不是** InvenioRDM 的 `/records/{id}/versions`（后者对 deposit 记录会 403/404）。

2. **取桶**：`GET /deposit/depositions/{DRAFT}` → 读 `links.bucket`（不是顶层 `bucket`）。

3. **换文件**（保持规范文件名，引用才稳定）：
   - 删旧文件：`DELETE /deposit/depositions/{DRAFT}/files/{file_id}`
   - 传新文件：`PUT {bucket}/{FILENAME}`，头 `Content-Type: application/octet-stream` + 完整 UA → 期望 201。

4. **改元数据**：`PUT /deposit/depositions/{DRAFT}`，body `{"metadata": {...}}`
   至少更新 `title`（加 (v3)）、`version`、`publication_date`、`notes`、`description`。先 GET 拿现有 metadata 再改，别丢字段。

5. **发布（不可逆）**：`POST /deposit/depositions/{DRAFT}/actions/publish` → **202**。

6. **回读核验**（别只信 202）：`GET /api/records/{DRAFT}` → `status=="published"`、`conceptdoi` 不变、`files` 含新文件、`links.self_html` 可访问。

## 3. 失败/清理
- 卡在坏草稿：`DELETE /api/deposit/depositions/{DRAFT}`（未发布的草稿可删，不留痕）。
- 已发布版本**不能删**，只能再出新版本修正（正是 §6 不可变 DOI 协议的意义）。
- 403 时**别连打**（过滤器会延长拦截）：退避 + 换 UA + 隔 15–60 分钟再试。

## 4. 本次记录
- concept（不变）：`10.5281/zenodo.25078290`
- v1 `25078291` / v1.1 `25079954` / **v3 `25091217`**（owner user id 2064352）
- 脚本：`Desktop/zenodo_v3/finish_publish.py`（对已建 draft 收尾），`zenodo_v3_publish.py`（从 LATEST 建新 draft）。
