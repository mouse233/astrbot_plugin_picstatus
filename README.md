# PicStatus

> [!IMPORTANT]
> **Fork 说明**
>
> 本仓库是 [exynos967/astrbot_plugin_picstatus](https://github.com/exynos967/astrbot_plugin_picstatus) 的个人 Fork，基于上游代码修改，可能与上游不同步。当前 Fork 相对上游的已落地改动如下：
>
> - 网络连通性检测使用 Google / Cloudflare 204 轻量探测点及百度 HTTPS 首页，并改为并行检测。
> - 系统采集、消息图片下载、头像获取和背景解析改为并行执行。
> - 新增共享 HTTP 客户端，复用连接池；配置代理时按代理地址缓存独立客户端。
> - 将 `psutil`、`cpuinfo` 等阻塞式采集移入线程池，避免阻塞 AstrBot 事件循环。
> - 插件启动时在后台查询并缓存 CPU 型号，缩短重启后首次生成状态图的等待时间。
> - 磁盘最多显示 8 个挂载点，进程仅对 TOP 候选读取内存信息。
> - CPU 占用改为短间隔采样，避免首次读取固定为 0%。
> - 修复 t2i 渲染失败时可能触发 `UnboundLocalError` 的问题。
> - 新增每张网卡累计上行/下行流量展示。

以图片形式展示当前设备的运行状态，方便在群聊或私聊中一眼查看 CPU、内存、磁盘、网络等指标。  
本插件基于 AstrBot 的 HTML 文转图（t2i）能力渲染，无需在插件内额外安装浏览器。

## 功能概览

- 显示当前主机关键指标：
  - CPU 使用率 / 物理核心数 / 逻辑线程数 / 主频信息
  - 内存 / 交换分区 使用情况
  - 各挂载盘空间占用 / TOP I/O 情况
  - 每张网卡的实时速率与累计上行下行流量
  - Google / Cloudflare 204 探测点与百度 HTTPS 首页的网络连通性及延迟
  - TOP 进程 CPU / 内存占用
- 头部展示：
  - Bot 头像（自动获取 QQ 头像或默认头像）
  - Bot 名称（支持配置显示文字）
  - AstrBot 运行时长 / 系统运行时长

当指令被触发时，插件会：

1. 收集当前系统状态（CPU / 内存 / 磁盘 / 网络 / 进程等）。
2. 选择背景图（优先使用消息中携带的图片，其次远程 API / 本地图）。
3. 通过 AstrBot 的 t2i 服务将 HTML 模板渲染为图片。
4. 将图片发送回当前会话。

### AstrBot t2i 服务

本插件依赖 AstrBot Core 提供的 HTML 文转图（t2i）能力：

- 请确保 AstrBot 已正确配置 t2i 服务（远程或本地）。
- 插件内部通过 `self.html_render(...)` 调用 AstrBot 的 t2i 渲染接口。

## 背景图来源逻辑

背景图由 `bg_provider.py` 与指令处理逻辑共同决定，优先级如下：

1. **消息中的图片**
   - 如果触发指令的消息中包含图片（`Image` 消息段），且 `file` 字段为 `http(s)` 链接，插件会尝试下载该图片作为背景。

2. **远程 API（loli）**
   - 环境变量 `PICSTATUS_BG_PROVIDER` 默认为 `"loli"`。
   - 当未使用消息内图片时，会调用 `https://www.loliapi.com/acg/pe/` 获取一张随机背景图。

3. **本地背景**
   - 若设置了环境变量 `PICSTATUS_BG_LOCAL_PATH`，且路径存在，则尝试读取该本地图片作为背景。

4. **内置默认背景**
   - 上述都不可用时，回退到 `res/assets/default_bg.webp` 作为背景。

## 采集内容一览

采集逻辑集中在 `collectors.py`，调用一次 `collect_all()` 会返回一个包含以下键的字典，供模板使用：

- CPU：
  - `cpu_percent`：CPU 总使用率
  - `cpu_count`：物理核心数
  - `cpu_count_logical`：逻辑线程数
  - `cpu_freq`：当前/最大主频（MHz/GHz）
  - `cpu_brand`：CPU 品牌型号
- 内存：
  - `memory_stat`：总量、已用、占比
  - `swap_stat`：交换分区总量、已用、占比
- 磁盘：
  - `disk_usage`：各挂载点已用/总量/占用百分比
  - `disk_io`：按读写总量排序的 TOP 几个磁盘 I/O
- 网络：
  - `network_io`：各网卡的实时上行/下行速率，以及该网卡累计上行/下行流量
  - `network_connection`：Google / Cloudflare 204 探测点与百度 HTTPS 首页的 HTTP 状态及延迟
- 进程：
  - `process_status`：按 CPU 使用率排序的 TOP 进程（CPU%、RSS 内存）
- 运行时间与系统信息：
  - `bot_run_time`：AstrBot 运行时长
  - `system_run_time`：系统启动至今的运行时长
  - `astrbot_version`：AstrBot 当前版本（如 `v4.17.6`）
  - `time`：当前时间字符串
  - `python_version`：Python 版本
  - `system_name`：系统名称（如 `Linux 6.8.0 (x86_64)`）

这些数据会被注入 Jinja2 模板，生成最终的状态图。

## 注意事项

- **性能与资源**
  - 插件在每次调用时都会采集系统状态，并行发起 Google / Cloudflare 204 请求及百度 HTTPS GET 请求；请在网络环境较差的机器上适当调整调用频率。
  - 获取背景图与头像图也会触发网络请求，超时时间默认为 5～10 秒。
- **平台兼容**
  - 头像获取逻辑目前主要针对 QQ（`aiocqhttp`）平台使用 qlogo 接口，其他平台会回退到内置默认头像。
- **安全**
  - 使用消息中的图片作为背景时，会直接请求图片 URL，请确保上游适配器对该字段进行了必要过滤。

## 特别感谢

- [nonebot-plugin-picstatus](https://github.com/lgc-NB2Dev/nonebot-plugin-picstatus) 作者:[LgCookie](https://github.com/lgc2333) 感谢nonebot2插件作者

- [jwxa](https://github.com/jwxa) 感谢新功能想法
