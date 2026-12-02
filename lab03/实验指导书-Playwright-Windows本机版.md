# 实验三：QQ邮箱采集（Playwright Windows 本机版）

本指南是原 Playwright 指导书的 **Windows 本机运行版**，不需要 Docker、WSL、课程可视化增量包或 `course_visual`。原文件 [实验指导书-Playwright版.md](./实验指导书-Playwright版.md) 保留不变。

本实验使用 Python、VS Code 和 Jupyter Notebook，在本机启动 Playwright 自带的 Chromium，人工扫码登录后采集本人或获准使用的练习邮箱。仅采集课程要求的小批量数据；不要尝试绕过登录、验证码或访问控制。

| 阶段 | 课时 | 完成效果 |
|---|---|---|
| 1. 本机环境与扫码登录 | 第1—2课时 | VS Code 中打开浏览器；扫码后进入收件箱 |
| 2. 采集和保存 | 第3—4课时 | 采集10封邮件，用pandas保存并核对CSV |
| 3. 滚动采集 | 第5—6课时 | 连续采集3批，按邮件ID去重 |
| 4. 详情正文 | 第7—8课时 | 逐封读取正文并返回；附件下载选做 |

## 开始前：准备 Windows 本机环境

### 1. 安装并打开工具

1. 安装可正常运行的64位 Python。建议使用 Python 3.11 或更新的稳定版本。
2. 安装 VS Code，并在扩展中安装 Microsoft 发布的 **Python** 和 **Jupyter** 扩展。
3. 在 VS Code 中打开本课程的 `lab03` 文件夹（菜单“文件 → 打开文件夹”）。后续命令都在这个文件夹的 PowerShell 终端中执行。
4. 确认终端当前位置是 `lab03`，并确认可用 Python：

```powershell
Get-Location
py --version
```

如果 `py` 命令不可用，可用 `python --version` 检查；以下命令中的 `py` 相应替换为 `python`。如果找不到 Python，请先安装 Python，并在 VS Code 中重新打开终端。

### 2. 创建环境并安装依赖

在 VS Code 的“终端 → 新建终端”中逐行执行。无需激活虚拟环境，可避免 PowerShell 执行策略造成的激活问题。

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install playwright pandas ipykernel
.\.venv\Scripts\python.exe -m playwright install chromium
```

Playwright 会下载与当前版本匹配的 Chromium。首次安装需要网络和足够磁盘空间；如果下载失败，把完整错误信息交给老师处理，不要改用 Docker/Linux 的浏览器或驱动路径。

`lab03/.gitignore` 应包含 `.venv/`，避免把整个 Python 环境提交到 GitHub；若没有这一行，请添加。`private_data/` 已用于存放原始邮件数据，不应提交。

### 3. 选择 VS Code 的 Python 和 Notebook 内核

1. 按 `Ctrl+Shift+P`，运行 **Python: Select Interpreter**，选择当前 `lab03\.venv\Scripts\python.exe`。
2. 新建 Notebook 后，在右上角 **Select Kernel** 中选择同一个 `.venv` 环境。
3. 在新 Notebook 单元运行：

```python
import sys
import pandas
import playwright
import ipykernel

print(sys.executable)
print("依赖导入成功")
```

输出的 Python 路径应包含 `lab03\.venv`。若导入失败，回到终端用 `.\.venv\Scripts\python.exe -m pip install ...` 安装缺失依赖，然后重新选择 Notebook 内核。

### 4. 新建 Notebook

在 `lab03` 中新建 `qqmail_lab03_playwright.ipynb`。按本指南的“单元1、单元2……”顺序添加代码，补全阶段要求的 `____` 后再运行。直接在 VS Code Notebook 单元中运行；其中的 `await` 由 Notebook 支持，不要用 `!python` 或 `%run` 执行这些代码。

为避免数据写到错误目录，开始时确认 Notebook 的工作目录：

```python
from pathlib import Path
print(Path.cwd())
```

输出路径应以本机的 `lab03` 文件夹结尾。如果不是，重新在 VS Code 打开 `lab03` 文件夹并重选 Notebook 内核。

## 第一阶段：本机浏览器与扫码登录（第1—2课时）

### 单元1：启动本机 Chromium

本机运行不需要 `sys.path`、`course_visual.prepare()`、Docker 显示服务或 Linux 专用启动参数。Playwright 启动其安装的 Chromium；`headless=False` 会显示浏览器窗口。

```python
from pathlib import Path
from uuid import uuid4
import pandas as pd
from playwright.async_api import async_playwright

PRIVATE = Path.cwd() / "private_data"
PRIVATE.mkdir(exist_ok=True)

p = await async_playwright().start()
browser = await p.chromium.launch(headless=False)
context = await browser.new_context(
    viewport={"width": 1000, "height": 720},
    accept_downloads=True,
)
page = await context.new_page()
page.set_default_timeout(20000)
```

如提示找不到浏览器，回到 VS Code 终端执行：

```powershell
.\.venv\Scripts\python.exe -m playwright install chromium
```

浏览器可以正常显示后再继续。不要把自己的浏览器 Cookie、登录态文件或密码写进 Notebook。

### 单元2：打开邮箱并等待扫码

```python
await page.goto("https://mail.qq.com/", wait_until="domcontentloaded")
print("请在弹出的 Chromium 窗口中扫码", flush=True)

# 在页面中找到登录后的“收件箱”控件。
inbox = page.____("____").get_by_text("收件箱", exact=True)

# 最长等待10分钟；出现后立即继续。
await inbox.____(timeout=____)
print("登录成功", flush=True)
await inbox.____()
```

| 关键函数 | 用途 |
|---|---|
| `page.goto(url)` | 打开网页 |
| `page.locator("选择器")` | 按CSS定位 |
| `get_by_text("文字", exact=True)` | 按完整文字定位 |
| `locator.wait_for()` | 等待元素出现 |
| `locator.click()` | 点击，自动等待可操作条件 |

600000毫秒等于10分钟。先在弹出的本机浏览器中人工扫码，程序再通过收件箱控件判断登录状态。若窗口被其他窗口遮挡，请切回 Chromium；若二维码失效，按网页提示重新加载，不要反复高频刷新。

**完成证据：** 登录代码、成功输出和收件箱截图。遮挡账号、邮件标题、内容及其他私人信息。

## 第二阶段：采集10封邮件并保存（第3—4课时）

### 单元3：自己找选择器

只给两条线索，其余在开发者工具中查找。VS Code 中运行时可在 Chromium 页面按 `F12` 打开开发者工具。

| 内容 | 线索 |
|---|---|
| 发件人姓名 | `.cmp-account-nick` |
| 广告聚合入口标记 | `.gg-unread-count`，应跳过 |

```python
ROW_CSS = "____"
SENDER_CSS = ".cmp-account-nick"
AD_CSS = ".gg-unread-count"
SUBJECT_CSS = "____"
TIME_CSS = "____"
HOVER_CSS = "____"
EMAIL_CSS = "____"
```

分别找一条邮件、主题、时间、发件人悬停区域和卡片中的邮箱。邮件行在行内查找；悬停后出现的邮箱卡片在整个页面中查找。

### 单元4：定义列表解析函数

```python
async def get_ids():
    await page.locator(ROW_CSS).first.wait_for()
    ids = await page.locator(ROW_CSS).evaluate_all(
        "rows => rows.map(row => row.getAttribute('data-mailid'))"
    )
    if not ids or not all(ids):
        raise ValueError("没有取得有效邮件ID，请检查页面和选择器")
    return ids


def get_row(mail_id):
    return page.locator(f'{ROW_CSS}[data-mailid="{mail_id}"]')


async def read_list_mail(mail_id):
    row = get_row(mail_id)
    if await row.locator(AD_CSS).____():
        return None
    sender = await row.locator(SENDER_CSS).____()
    subject = await row.locator(SUBJECT_CSS).____()
    time_text = await row.locator(TIME_CSS).____()

    await row.locator(TIME_CSS).____()
    await page.locator(EMAIL_CSS).____(state="hidden")
    await row.locator(HOVER_CSS).____()
    await page.locator(
        ".mail-list-page .ui-float-scroll-body-scrolling"
    ).____(state="hidden")
    await row.locator(HOVER_CSS).____()
    await page.locator(EMAIL_CSS).____(state="visible")
    email = await page.locator(EMAIL_CSS).____()
    return {
        "邮件ID": mail_id,
        "发件人": sender,
        "邮箱": email,
        "主题": subject,
        "时间": time_text,
    }
```

| 关键函数 | 用途 |
|---|---|
| `locator.count()` | 统计匹配数 |
| `locator.inner_text()` | 读取显示文字 |
| `locator.hover()` | 鼠标悬停 |
| `locator.scroll_into_view_if_needed()` | 必要时滚动到可见区域 |
| `locator.wait_for(state="hidden")` | 等待元素消失 |
| `locator.wait_for(state="visible")` | 等待元素出现 |

先移走鼠标并等上一张邮箱卡片消失，再滚动并悬停当前邮件的发件人，可以减少误读上一封卡片邮箱的情况。

### 单元5：采集10封

```python
basic_records = []
for mail_id in await get_ids():
    record = await read_list_mail(mail_id)
    if record is None:
        continue
    basic_records.____(record)
    if len(basic_records) == ____:
        break
print("成功采集：", len(basic_records))
```

如果页面当前可见的普通邮件不足10封，先记录实际结果和原因，不要为了凑数抓取无关页面或其他用户数据。

### 单元6：用pandas保存和回读

```python
def save_records(records, filename, columns):
    df = pd.____(records, columns=columns)
    path = PRIVATE / filename
    df.____(path, index=____, encoding="utf-8-sig")
    return path


def read_records(path):
    return pd.____(path, dtype=str, keep_default_na=False)


BASIC_COLUMNS = ["发件人", "邮箱", "主题", "时间"]
basic_path = save_records(basic_records, "mail_basic.csv", BASIC_COLUMNS)
basic_df = read_records(basic_path)
print("CSV记录数：", len(basic_df))
basic_df.head(10)
```

提示：`DataFrame()` 建表，`to_csv()` 保存，`read_csv()` 回读。`index=False` 不额外写入行号；`utf-8-sig` 便于用 Excel 查看中文。

**完成证据：** 字段提取与pandas代码；10条记录的回读结果；第一条、中间一条、最后一条与网页一致的脱敏核对截图。

## 第三阶段：滚动采集与ID去重（第5—6课时）

### 单元7：补全滚动和批次循环

先在开发者工具中找到实际滚动容器。`scrollTop` 是当前滚动位置，`clientHeight` 是一屏高度，`scrollHeight` 是内容总高度。滚动后等待列表邮件ID变化，再读取下一批。

```python
SCROLL_CSS = "____"


def get_box():
    return page.locator(SCROLL_CSS)


async def parse_batch(mail_ids, seen_ids, include_details=False, max_mails=0):
    result = []
    for mail_id in mail_ids:
        if max_mails and len(seen_ids) >= max_mails:
            break
        if ____:
            continue
        record = await read_list_mail(mail_id)
        if record is None:
            continue
        if include_details:
            record.update(await read_detail(mail_id))
        result.____(record)
        seen_ids.____(mail_id)
    return result


async def collect_batches(include_details=False, max_mails=0):
    await inbox.click()
    await page.locator(ROW_CSS).first.wait_for()
    await get_box().evaluate("box => box.scrollTop = 0")
    records, seen_ids = [], set()
    for batch in range(____):
        top = await get_box().evaluate("box => box.scrollTop")
        result = await parse_batch(
            await get_ids(), seen_ids, include_details, max_mails
        )
        records.extend(result)
        print(f"第{batch + 1}批，新增{len(result)}，累计{len(seen_ids)}")
        if batch == 2 or (max_mails and len(seen_ids) >= max_mails):
            break
        box = get_box()
        height = await box.evaluate("box => box.clientHeight")
        full_height = await box.evaluate("box => box.scrollHeight")
        next_top = min(____, full_height - height)
        if next_top <= top:
            print("已到列表末尾")
            break
        old_ids = await get_ids()
        await box.evaluate(
            "(box, value) => box.scrollTop = value", next_top
        )
        await page.____("""data => {
            const ids = Array.from(document.querySelectorAll(data.selector),
                                   node => node.getAttribute('data-mailid'));
            return ids.length > 0 && JSON.stringify(ids) !== JSON.stringify(data.ids);
        }""", arg={"selector": ROW_CSS, "ids": old_ids})
    return records, seen_ids
```

提示：`in` 判断ID是否已见，`append()` 加记录，`set.add()` 加ID，`wait_for_function()` 等待JavaScript条件成立。3批共用同一个去重集合。

### 单元8：执行并保存3批

```python
PAGE_COLUMNS = ["邮件ID"] + BASIC_COLUMNS
page_records, seen_ids = await collect_batches()
page_path = save_records(page_records, "mail_pages.csv", PAGE_COLUMNS)
page_df = read_records(page_path)
print("CSV记录数：", len(page_df))
print("唯一ID数：", page_df["邮件ID"].nunique())
print("重复ID数：", page_df["邮件ID"].duplicated().sum())
```

实际采集数取决于收件箱内容和滚动加载情况；提前到达列表末尾时，如实记录批次数量。

### 单元9：验证重复采集不会新增

```python
replay_ids = [r["邮件ID"] for r in page_records[:5]]
assert replay_ids, "先成功采集一些邮件，再做重复验证"
before = page_path.read_bytes()
replayed = await parse_batch(replay_ids, seen_ids)
print("重复采集新增：", len(replayed))
save_records(page_records + replayed, "mail_pages.csv", PAGE_COLUMNS)
print("CSV内容未变：", before == page_path.read_bytes())
```

重复验证必须在同一次 Notebook 运行中复用 `seen_ids`。关闭浏览器或重启内核后重新覆盖 CSV，不足以证明去重逻辑有效。

**完成证据：** 滚动、等待和去重代码；批次日志；CSV记录数、唯一ID数；重复新增0条的结果截图。

## 第四阶段：详情正文（第7—8课时）

### 单元10：定义读取正文函数

自己查找正文容器和“返回”控件。`BACK_TEXT` 填控件显示的完整文字。

```python
BODY_CSS = "____"
BACK_TEXT = "____"
DOWNLOAD_ATTACHMENTS = False


async def read_detail(mail_id):
    top = await get_box().evaluate("box => box.scrollTop")
    row = get_row(mail_id)
    await row.locator(SUBJECT_CSS).____()
    try:
        body_node = page.locator(BODY_CSS)
        await body_node.____(state="____")
        body = (await body_node.____()).strip()
        files = ""
        if DOWNLOAD_ATTACHMENTS:
            files = await download_attachments(mail_id)
        return {"正文": body, "附件文件": files}
    finally:
        await page.get_by_text(BACK_TEXT, exact=True).____()
        await get_box().wait_for()
        await get_box().evaluate(
            "(box, value) => box.scrollTop = value", top
        )
        await get_row(mail_id).wait_for(state="attached")
```

提示：`click()` 点击；`wait_for(state="attached")` 等待节点回到DOM；`inner_text()` 读取文字。`finally` 确保读取过程中出现错误时也尝试返回列表。

### 单元11：先试3封

```python
DETAIL_COLUMNS = PAGE_COLUMNS + ["正文", "附件文件"]
trial_records, _ = await collect_batches(
    include_details=____, max_mails=____
)
trial_path = save_records(
    trial_records, "mail_details_trial.csv", DETAIL_COLUMNS
)
trial_df = read_records(trial_path)
print(
    trial_df[["邮件ID", "正文"]]
    .assign(正文长度=trial_df["正文"].str.len())
)
```

先核对3封正文与网页是否一致，以及返回后能否继续下一封。不要在屏幕或 Notebook 输出中展示完整私人正文。

### 单元12：正式采集正文

```python
detail_records, _ = await collect_batches(include_details=____)
detail_path = save_records(
    detail_records, "mail_details.csv", DETAIL_COLUMNS
)
detail_df = read_records(detail_path)
print("正文CSV记录数：", len(detail_df))
print("重复ID数：", detail_df["邮件ID"].duplicated().sum())
```

正文CSV共7列：邮件ID、发件人、邮箱、主题、时间、正文、附件文件。未下载时附件列为空。正文含换行时，用pandas统计记录数，不要按文本行数统计。纯图片邮件如实注明，不要求OCR。

### 单元13：选做附件下载

附件下载选做。不做时保持 `DOWNLOAD_ATTACHMENTS = False` 并跳过本单元。只下载本人或获准使用的无敏感练习附件。

```python
ATTACH_CSS = "____"
DOWNLOAD_TEXT = "____"


async def download_attachments(mail_id):
    cards = page.locator(ATTACH_CSS)
    if await cards.count() == 0:
        return ""
    folder = PRIVATE / "attachments" / mail_id / uuid4().hex[:8]
    folder.mkdir(parents=True, exist_ok=False)
    files = []
    for number, card in enumerate(await cards.all(), 1):
        async with page.expect_download(timeout=90000) as event:
            await card.get_by_text(DOWNLOAD_TEXT, exact=True).click()
        download = await event.value
        name = Path(download.suggested_filename.replace("\\", "/")).name
        target = folder / f"{number:02d}_{name}"
        await download.save_as(target)
        files.append(str(target.relative_to(PRIVATE)))
    return "\n".join(files)


DOWNLOAD_ATTACHMENTS = True
attachment_records, _ = await collect_batches(
    include_details=True, max_mails=3
)
attachment_path = save_records(
    attachment_records, "mail_attachments_trial.csv", DETAIL_COLUMNS
)
print(read_records(attachment_path)[["邮件ID", "附件文件"]])
DOWNLOAD_ATTACHMENTS = False
```

**完成证据：** 正文函数、3封核对样本、正文长度、正式CSV条数和返回后继续处理的截图。附件选做时仅展示文件名和大小，不能上传私人附件。

## 保存、脱敏与提交

- 原始CSV和附件保留在本机 `private_data/`，不要上传到 GitHub、学习通或聊天中。
- 按课程要求，将脱敏后的数据另存到 `data/`，文件名加 `_public`；确认姓名、邮箱、主题、正文及附件名称等信息已脱敏。
- 截图放在 `images/`。提交前检查 Notebook 输出，清除登录二维码、账号信息、私人邮件内容、文件路径及其他敏感信息。
- 使用 [实验报告-Playwright版.md](./实验报告-Playwright版.md) 填写报告。运行环境填“Windows 本机、VS Code、Python、Playwright”，如实记录实际版本和结果。
- 按课程要求提交自己编写的 `qqmail_lab03_playwright.ipynb`、实验报告、脱敏CSV和截图。不要提交 `.venv/`、原始邮件、附件、Cookie、登录态或密码。

结束时保存 Notebook，然后运行：

```python
await browser.close()
await p.stop()
```

关闭 Chromium 后登录状态不会作为实验文件保存；下次运行时按页面要求重新扫码。
