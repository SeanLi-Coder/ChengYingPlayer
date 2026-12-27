# 快手 JSON 包装视频清单修复与 7 条最高画质交付

- Base：`28a2434b`（`main`，v0.2.96 / build 107）
- Branch：`qwen/kuaishou-video-download-fix`
- 来源：用户截图中的本地 Qwen 会话“分析zcode快手下载会话”，以及该会话的
  [快手工作日志](2026-09-25-glm-kuaishou-worklog.md)。Qwen 会话最后停在额度
  用完后的 Instagram review 后续，并未处理本轮 7 个新链接；当前快手代码仍为
  v0.2.38 引入、后续沿用至今的实现。
- 范围：快手视频详情解析、GraphQL 错误分类、该项的离线回归与来源清单。
  未改播放器 UI、队列策略、图片/图集逻辑、其它平台或已安装 App。

## 现象与根因

用户给出 7 个 `https://www.kuaishou.com/f/...` 分享链接，并要求最高画质。
用 v0.2.96 源码实测，7 条都能在 Chrome 中打开作品并返回完整详情，但
`app.kuaishou.parse_video` 对 7 条都得到 `Video.media_type == "video"` 且
`assets == []`，生产发现随后报
`Kuaishou returned no verified video data`。近期本机下载中心里两条快手失败
记录的 `items == 0` 也与该结果一致。

当前真实详情有三处和旧解析器假设不一致：

1. 主视频地址的域名是 `*.djvod.ndcimgs.com`，不在 `MEDIA_DOMAINS` 中。
   站方同时返回了旧可信 CDN（`*.kwaicdn.com`）的 `backupUrl`，但旧解析器
   没有读懂新的包装格式，因此把唯一可信的备用地址也丢掉了。
2. `manifest` 中的 `backupUrl` 是
   `{"type":"json","json":[...]}`；`manifestH265` 和 `videoResource`
   自身也包成 `{"type":"json","json":{...}}`。旧 `_urls` 只认
   `dict["url"]`/裸字符串，旧 `parse_video` 直接 `_object()` 后的 wrapper
   里没有 `adaptationSet`，所以两者全部被静默忽略。
3. 新 representation 不再带 `videoCodec`，而字段名仍明确给出编码来源：
   `manifestH265` 是 HEVC，`videoResource` 下有 `h264`/`hevc` 键；
   `manifest` 是默认 H.264 面。旧代码会把它们全部视为未知 codec，无法按
   编码分组比较高画质。

另在本轮实站探测中遇到 `errors: [{"message":"Need captcha"}]`、
`data.visionVideoDetail: null`、`data.captcha: {...}` 的 GraphQL 错误信封。
旧代码只取已为空的 `data.visionVideoDetail`，把它误报为“缺少作品/作者身份”；
现在先过既有 `response_error` 分类器，抛出 `verification_required`
认证错误，不尝试求解或绕过验证码。

## 修复

修改文件：

- `Tools/DownloaderHelper/vendor/rednote/app/kuaishou.py`
  - 新增 `_manifest_object`，最多解开两层 `type=json` 描述器后读取 manifest。
  - `_urls` 支持 `type=json` 的字符串/列表描述器，也保留旧的裸字符串、列表和
    `{"url": ...}` 形态；`backupUrl` 解码后仍逐 URL 执行既有 HTTPS/端口/
    主机可信检查。
  - 仅在 representation/root 没有显式 `videoCodec` 时，才用
    `manifestH265` 或 `videoResource` 的字段/资源名推断 codec；显式值仍优先。
  - GraphQL 信封中的 `errors[].message` 在读取空操作 payload 前传入
    `response_error`。
- `Tools/DownloaderHelper/tests/test_kuaishou.py`
  - 真实结构的脱敏合成 fixture：JSON 包装 manifest/URL、无 `videoCodec`、
    新主 CDN 与可信旧 CDN 备用、较低分辨率候选并存；覆盖两种最高档 codec、
    较低分辨率被过滤、主域名未被加入白名单、缺少可信备用时 fail-closed。
  - 把旧的“未知 codec 不互比”测试改为验证字段来源推断出的 H.264/HEVC。
  - 覆盖 GraphQL `Need captcha` 信封必须成为 `verification_required`。
- `Tools/DownloaderHelper/UPSTREAM.md`、`upstream-manifest.json`
  - 记录本轮集成补丁，只更新 `app/kuaishou.py` 的 `integration_files` 哈希。

安全与画质门禁未放宽：没有把 `ndcimgs.com` 加入 `MEDIA_DOMAINS`，
没有接受无声明尺寸/未知主机，没有降分辨率、转码或去掉任何校验。
新 fixture 中所有 manifest 的可验证尺寸只有 `720x1280`，解析器仍只输出
最高像素档；两个同分辨率 codec 均保留为并列候选，由既有生产引擎按固定顺序
尝试，验收下载为 H.264。

## 离线验证

命令均在仓库根目录运行，Python 使用已配置的 `.build/glm-tests`，并清除
`PYTHONPATH` 以避开 Qwen 环境注入的 anyio 版本：

```text
env -u PYTHONPATH .build/glm-tests/bin/python Tools/DownloaderHelper/verify_vendor.py
  Vendored downloader 1.2.23 integrity verified.
env -u PYTHONPATH .build/glm-tests/bin/python -m ruff check Tools/DownloaderHelper --exclude vendor
  All checks passed!
env -u PYTHONPATH .build/glm-tests/bin/python -m pytest -q -rs Tools/DownloaderHelper/tests/test_kuaishou.py \
  Tools/DownloaderHelper/tests/test_kuaishou_frontend.py \
  Tools/DownloaderHelper/tests/test_kuaishou_album_integrity.py \
  Tools/DownloaderHelper/tests/test_kuaishou_request_replay.py \
  Tools/DownloaderHelper/tests/test_kuaishou_resume_fingerprints.py
  318 passed
env -u PYTHONPATH .build/glm-tests/bin/python -m pytest -q -rs Tools/DownloaderHelper/tests
  2018 passed, 65 subtests passed (主机权限；无主机权限时 5 个环境相关用例失败)
env -u PYTHONPATH .build/glm-tests/bin/python Tools/DownloaderHelper/run_upstream_tests.py
  1405 passed
node Tools/DownloaderProxyUITests/main.mjs
  PASS: 63 proxy UI checks
bash Tools/DownloadCenterTests/run.sh
  Download center checks passed: 332
env -u PYTHONPATH python3 -B Tools/SparkleUpdateTests/test_release_policy.py
  Ran 19 tests — OK
env -u PYTHONPATH python3 -B Tools/SparkleUpdateTests/test_release_delivery.py
  Ran 20 tests — OK
git diff --check
  无输出
```

新增 3 项测试、改名 1 项（2015 → 2018）。上述 5 个默认沙盒失败是
`mkdir` 特殊文件名返回 `EPERM` 而非 macOS 期望的 `EILSEQ`，以及 `ps`
子进程被沙盒拒绝；同命令在主机权限下 2018 项全过，未改测试期望。

## 实站验证与交付

真实来源为 7 个用户给定分享链接，最终作品 ID：
`3x9rzvi6yeywxyy`、`3xpnkckdbcvvf59`、`3xar8hktgk3ncc2`、
`3xrd3anwt7v88z9`、`3xug576vqtm6zrk`、`3xxkya7j82vwpw9`、
`3x6m5ayvzxe3f4s`。

7 条从当前登录的 Chrome 页面内取得完整 SSR 状态，全部由生产
`apollo_operations` + `parse_video` 解析成功；逐项检查所有
`manifest`/`manifestH265`/`videoResource` 的 representation，尺寸集合均只有
`{(720, 1280)}`，没有更大档可用。每条都得到 H.264 与 HEVC 两个同最高档候选。
共 7 个视频，31,923,640 字节；全部 FFprobe 为 720x1280、H.264 + AAC，
完整 `ffmpeg -v error -i <file> -f null -` 退出 0，逐文件大小与 SHA-256
和独立清点一致，写入目录无 `.original-media-*.part`残留。

最终文件位于用户配置的正常下载根 `/Users/lixiang/Downloads` 下，按原生
作者目录布局保持 7 个文件（不覆盖）；作者目录为：`伟傅傅`、`@玉玉啊`（3 条）、
`你好紧张女士`、`xqy`、`刘老板`。逐条文件名/字节数：

| # | 作品 ID | 字节 | 作者目录 |
| ---: | --- | ---: | --- |
| 1 | `3x9rzvi6yeywxyy` | 4,455,813 | `伟傅傅` |
| 2 | `3xpnkckdbcvvf59` | 2,310,102 | `@玉玉啊` |
| 3 | `3xar8hktgk3ncc2` | 3,522,904 | `@玉玉啊` |
| 4 | `3xrd3anwt7v88z9` | 5,177,979 | `你好紧张女士` |
| 5 | `3xug576vqtm6zrk` | 7,479,400 | `@玉玉啊` |
| 6 | `3xxkya7j82vwpw9` | 4,050,865 | `xqy` |
| 7 | `3x6m5ayvzxe3f4s` | 4,926,577 | `刘老板` |

下载完成后，`/Users/lixiang/Downloads` 下这 7 个文件已被移走；2026-12-28
最终复核时在 `/Users/lixiang/Documents/SamsungDisk/快手/` 找到 7 个同名
成品（另有作品 ID 命名的同内容副本），逐项字节数与 SHA-256 与本轮下载
报告一致，文件时间也是下载时的 2026-12-27 03:23–03:24。本轮没有删除或
移动它们，也没有重复下载、覆盖或修改原文件。

实站路径说明（不把旁路探测写成完整 CI/App 验收）：

- 修复后匿名 `MediaDownloader.discover → download_item` 曾完整跑通第 1 条
  （写入独占临时目录后清理，720x1280 H.264+AAC，FFprobe 一致）。
- 随后连续匿名探测在若干链接后碰到快手的 `Need captcha`。修复后的分类器
  已把它正确报为 `verification_required`。最终 7 条交付改用当前已登录 Chrome
  页面内取到的状态（不读取/导出 Cookie 和临时签名地址），将解析后的
  `Result` 注入本次 `MediaDownloader.discover` / `download_item` 的同一进程
  内存路程，避免再次刷新触发验证码；生产 transfer、尺寸/时长/完整性检查和
  原子写入路径均未改动。Chrome 仅开过本轮专用临时窗口，已关闭；没有改
  Chrome 配置、用户下载设置或已安装 App。
- 本机 DSH 进程无 macOS 文件访问权限，不能直接读取 Chrome 配置数据库
  （`Operation not permitted`）；因此没有把“自动读 Chrome Cookie 的完整
  Playwright 发现”作为本轮 7 条全通过的依据。用户 App 仍为 v0.2.96，
  源码修复须待随新版本发布后才进入安装版。

## 发布与公开核验（2026-12-28）

- 实现/标签提交：`0345f32a`（`v0.2.97` / build `108`）；分支
  `qwen/kuaishou-video-download-fix`，已快进合并到 `main` 并推送。
- 标签流水线 `51997088943`：首轮 `media-helper-tests` 通过，
  `build-apple-silicon` 因未分配到 macOS hosted runner 在 15 分钟后被取消；
  通过 GitHub UI 定向重跑失败作业，attempt 2 的 `build-apple-silicon` 于
  2026-12-28 03:19 前通过，`publish-release` 成功。公开版本于
  **北京时间 2026-12-28 03:20:31** 发布。
- 主线流水线 `51996943484`：`build-apple-silicon` 在 attempt 1 用 45 分 10 秒
  成功；其 `media-helper-tests` 在 attempt 1、2、3 均未取得 runner（15 分钟
  排队后取消，steps 为空，不是测试断言失败），因此主线整 run 仍为 failure。
  同一提交的标签 run 已实际通过全部测试和构建，不把 runner 排队取消伪报成
  代码失败，也不改写或移动已推送的 tag。
- 记录提交 `f3cf0a02` 后的最终主线 run `52172581429` 中，
  `media-helper-tests`（21:15–21:36 UTC）与 `build-apple-silicon`
  （21:15–22:02 UTC）均 success，最终 main CI 通过；旧 run 的 runner 取消
  记录保留在历史中。
- 独立公开核验：`env -u PYTHONPATH python3 other/verify_public_release.py
  --tag v0.2.97 --build 108 --previous-directory
  build/ReleaseVerification.noindex/release-v0.2.96-public.d5drogvt
  --delta-tool .build/sparkle-artifact/bin/BinaryDelta --helper-build-id
  e52b428175bf6ba63cb3f691edf51168dd1d6d339bd81ddfedd7ddfe8d7baba9
  --output-parent build/ReleaseVerification.noindex` 退出 0，报告目录
  `build/ReleaseVerification.noindex/release-v0.2.97-public.lt9e1ra0/`。
  报告确认匿名 latest 与固定更新源一致、8 个资产齐全、旧公钥验签通过、
  完整 DMG 169,990,611 字节（SHA-256 以 `7e49ec5d…` 开头）与 build 107→108
  增量 933,970 字节（SHA-256 以 `ffa9d320…` 开头）的完整字节一致，增量还原的
  应用／签名／冻结 helper 与完整包逐项一致，测试卷卸载且测试 App 清理成功。
  冻结 helper 自检（含 Cookie 离线测试、诊断 API、Dolby Vision／HDR10+ 剪辑）
  通过；helper 身份 `e52b428175bf6ba63cb3f691edf51168dd1d6d339bd81ddfedd7ddfe8d7baba9`。
- 测试卷与测试 App 均已清理；本机正式安装仍是 v0.2.96，未替换用户 App。

## 状态

- 修复分支：`qwen/kuaishou-video-download-fix`
- 版本：`0.2.97` / build `108`，已发布并经独立公开核验
- 剩余边界：主线 CI 的 runner 排队取消（以上）；历史安装版升级由用户现有
  自动更新流程完成。
