# MRRC-FT8 — Headless FT8/FT4 Server

WSJT-X 3.0.2 (Improved fork) DSP Worker + Python FastAPI 服务器 + 横屏移动 Web 远程。
设计记录见 `SDD/`（TeamSD 15 章）。

## 构建与运行

```bash
# 1. DSP 核心库（需要 gfortran-mp-13 + fftw3f）
cmake -S dsp -B dsp/build -DCMAKE_Fortran_COMPILER=gfortran-mp-13
cmake --build dsp/build -j

# 2. Python 环境
python3 -m venv venv && venv/bin/pip install -e '.[dev]'

# 3. 运行
OMP_STACKSIZE=10M venv/bin/python -m server.main
```

WSJT-X Improved 的 `sync8var` 在线程栈上分配大型工作数组；必须沿用
upstream GUI 的 `OMP_STACKSIZE=10M`。生产 Worker 启动代码须在首次导入
NumPy/SciPy、加载 `wsjt_core` 或触发 OpenMP runtime 前执行
`os.environ.setdefault("OMP_STACKSIZE", "10M")`，不可在 runtime 已加载后补设。

## 测试

```bash
venv/bin/python -m pytest tests/
```

## 模块表

| 路径 | 职责 |
| --- | --- |
| `dsp/` | Fortran shim + CMake → `wsjt_core` 共享库（FT8/FT4 解码/编码） |
| `dsp/ft8_stdcall.f90` | 从 WSJT-X `lib/qra/q65/q65_set_list.f90:66-97` 等价提取的标准呼号判定；隔离无关 Q65 链；由 `test_ft8_encode.py` fresh-build 回归 |
| `dsp/cmake/improved-ft8.cmake` | Improved `ft8var` 的显式、无 glob 最小源清单 |
| `dsp/wsjt_partition.f90` | 将合法整数频点精确、无重叠地分配到 1–12 个相邻 OpenMP 分带 |
| `dsp/wsjt_a8_gate.f90` | 以 OpenMP atomic 管理普通解码命中 Rx 附近时的 A8 请求门控 |
| `dsp/wsjt_improved.f90` | Improved profiles 0–4、确定性 A8 owner、严格 OpenMP team 校验和纯 Fortran batch 调度 |
| `dsp/wsjt_test_hooks.f90` | 仅 `MRRC_FT8_TEST_HOOKS=ON` 时编译的非生产 direct-A8 测试入口 |
| `server/core/` | DSP Worker/supervisor；ctypes 绑定 wsjt_core；全局 DSP lock |
| `server/engine/adif_import.py` | JTDX `wsjtx_log.adi` 容错解析（容忍半行写入）+ 去重键 `(dx_call, utc开始日期, started_utc, band)`（跨午夜 QSO 以开始日为准）+ 完成时刻 ±120 s 跨源窗口去重（防 RUMLogNG 拉取行因 TIME_ON 偏差被再导入）+ `sync_jtdx_log` 幂等增量导入；启动 + 每小时由 main.py 调度 |
| `server/engine/msgparse.py` | 37 字符解码文本→结构化字段（等价 WSJT-X `decodedtext.cpp` 最小子集）；定向 CQ 指令识别（`CQ OC/NA/…` 大洲、`POTA` 等活动标签、三位分区号、粘连 `CQDX`，等价 `CQersCall` 可选组）——指令永不成为回复呼号 |
| `server/engine/dxcc.py` | 仓库内 `cty.dat`（country-files ADIF 格式）解析 + 呼号→DXCC 实体 lookup（`=`精确 / `(23)`数字替换 / 最长前缀）+ `dxcc_summary` 全量统计（总数/实体列表/波段矩阵）+ `worked_index`/`decode_highlight` JTDX 风格解码行分类（`highlight` 字段：my_call/new_dxcc[/band]/new_call[/band]/new_grid[/band]/worked，优先级从高到低） |
| `server/main.py` 自动呼叫 | decode 消息带 `is_new_dxcc`（实体已通联判定）；开关 `auto_call_new_dxcc` 开启后服务端对第一个新 DXCC CQ 自动通联（`auto_call_candidate` 纯函数 + `safety.arm` + `sequencer.reply_to`，不打断当前 QSO） |
| `server/engine/band_hunter.py` | NFR-088 波段猎人：轮询外部 `/api/band_hunt`（HTTP 唯一跨库边界，pskreporter 侧），`rank_bands`/`decide_switch` 纯函数过滤已通联实体并排序（pskreporter 实体名→cty 规范名归一化：Germany/Malaysia/Turkey 别名）；`MRRC_FT8_BAND_HUNT_URL`（默认空=关闭）+ 设置 `auto_band_hunt` 双闸门；空闲时经现有 rig 调谐路径切频，再由自动呼叫闭环 |
| `server/engine/` | 编排器（UTC 时隙）、音频 RX/TX、rig（rigctld）、sequencer、TX 链路（dsp_encode 编码、tx_driver 时隙奇偶泵 + I9 决策窗口/fit guard + TX 频率跟随 sequencer 伙伴偏移、tx_frequency 占用环/CQ 空闲频点、cq_loop 自动 CQ 循环、qso_log 落库助手）、waterfall（3 kHz 频谱）、ADIF；音频采集运行在独立子进程（capture_proc，进程边界隔离 CoreAudio 会话退化）；UtcRing 按绝对序号 `X % capacity` 寻址；device_config（`data/device-config.json` 读写、原子写、优先级合并；rig 型号/串口/波特率/停止位/模式 + 音频 in/out 独立设备与输入声道） |
| `server/web/` | FastAPI REST/WS + 移动 PWA 静态资源（含 `band.js` 波段选择）；`server/main.py` 另挂载 `/desktop` → `desktop/ft8web/dist`（`os.path.isdir` 守卫，dist 缺失时服务器照常启动）；`/api/v1/devices` 设备配置（HAMLIB rig + 音频，保存/应用重启） |
| `desktop/ft8web/` | 桌面客户端（ft8web 壳 + 服务器大脑，GPL v3 派生）：React 19 + Vite + Tailwind；**浏览器零 DSP/音频/PTT** — 解码/waterfall/收发/日志全部走服务器 REST + 三路 WS（`/api/v1`、`/ws/v1/{state,decodes,waterfall}`）；适配层 `mrrcClient.ts`/`mrrcStreams.ts`/`useServerFT8.ts`（隐式控制租约 + 5 s 心跳对齐 §15.4）；登录门 + `last_tx` 快照显示发出的消息。`dist/` 与 `node_modules/` gitignore — **电台部署须本地 `npm run build`**（见其 README）。单击解码行=select（永不发射）、双击=回复（移动 PWA 惯例） |
| `deploy/` | Caddyfile（模板+live 实例）、Caddy root LaunchDaemon、systemd unit、macOS LaunchAgent（密码哈希经 `python -m server.main --hash-password` bootstrap）；`restart.sh` 串口占用守卫（AD-008：rigctld 启动前检测非 rigctld 持有者，冲突 fail-fast，`MRRC_FT8_SKIP_SERIAL_GUARD=1` 应急跳过）；注意 `restart.sh` 会杀掉本站 `rigctld`（`pgrep -x rigctld`）但会**自动保活其他电台的共享 daemon**（按 `-t $RIGCTLD_PORT` 区分：非本站 rigctld 快照命令、本站 rigctld 就绪后原样恢复，如旧 MRRC 项目共用的 IC-M710@4531）；启动前读 `data/device-config.json`（存在时覆盖 RIG_* 参数） |
| `acceptance/` | 硬件验收脚本（FT-710 real-radio：preflight/monitor/`--tx`，不进 pytest） |
| `rumlog_sync/` | 独立 QSO 双向同步（AD-016）：FT8 db ↔ RUMLogNG；AppleScript 推送（WSJT-X UDP 2237 保留为备用）+ 只读 Core Data 轮询；Z_PK 游标、rumlog_uuid 幂等、±120 s 去重窗口（滑窗 + 空 band 通配，与拉取确认同谓词）、待推送副本若同 QSO 已有已确认兄弟行则直接确认不推送、RUMLogNG 为准、推送闭环重推；`python -m rumlog_sync` + crontab `*/5` + flock |
| `rumlog_dedup/` | RUMLogNG 重复清理工具（AD-016 受控一次性例外）：只读扫描重复（同同步谓词 + 簇时间跨度≤窗口防链式误并）；默认 `--dry-run`，`--apply --yes --backup DIR` 才写（SQLite online-backup 快照校验 + 拒绝 RUMLogNG 运行中写入）；保留最早时刻行 + merge-then-delete；`python -m rumlog_dedup` |
| `wsjtx-3.0.2/` | vendor 参考源码（只读，禁止修改；gitignore，仅本地构建/校验用，不入库） |
| `tests/` | pytest；ft8sim/ft4sim 合成信号回归 |

## 铁律（constraints.json 强制）

- 进解码器音频恒为 **12 kHz int16 单声道**；TX 波形恒为 48 kHz。其他采样率禁止进 DSP。
- 所有 DSP 调用必须经 `server/core/binding.py` 的全局锁（packjt77 全局状态）。
- DSP 只能在独立 Worker 中运行；OpenMP 线程只在 Fortran 聚合结果，禁止回调 Python。
- TX 只能经 sequencer + PTT watchdog；禁止阻塞式 PTT 确认循环。
- UTC 时隙对齐一律 `floor(epoch / TRperiod)`。
- 串口唯一 owner 是 rigctld；任何模块不得直接 open 串口设备。
- 公网入口仅 Caddy 80/443；FastAPI/rigctld 只监听本机；WebSocket 禁止 URL token。
- 多会话只有一个控制租约；任何已认证会话均可紧急 STOP TX。
- 不修改 `wsjtx-3.0.2/` 内任何文件；补丁副本放 `dsp/patched/` 并在此登记。
- `dsp/ft8_stdcall.f90` 是 headless 最小链接适配，不属于 Improved 算法补丁；必须与上述 vendor 行保持等价，禁止扩展为 Q65 依赖。

## Vendor 补丁副本登记

| 本地文件 | Origin / revision | 唯一差异 | 原因 | 回归 |
| --- | --- | --- | --- | --- |
| `dsp/patched/encode174_91var.f90` | WSJT-X Improved 3.0.2 `lib/ft8var/encode174_91var.f90` | 一处 `include '/lib/ft8/ldpc_174_91_c_generator.f90'` 改为相对 include | relocatable headless build | `test_vendor_policy.py` 逆替换 byte-identical + Improved synthetic profiles |
| `dsp/patched/osd174_91var.f90` | WSJT-X Improved 3.0.2 `lib/ft8var/osd174_91var.f90` | 相对 LDPC include；将 `first_osd` 检查完整置于 named critical 内 | relocatable build；并发只初始化一次生成矩阵 | 精确正/逆变换 + 并发 profile stress |
| `dsp/patched/four2avar.f90` | WSJT-X Improved 3.0.2 `lib/ft8var/four2avar.f90` | 相对 FFTW include；plan registry 设为 `THREADPRIVATE` | relocatable FFTW；线程私有 plan/address cache | 精确正/逆变换 + 重复并发 region stress |
| `dsp/patched/ft8_mod1.f90` | WSJT-X Improved 3.0.2 `lib/ft8var/ft8_mod1.f90` | `dd8` 设为 `THREADPRIVATE` | 每个分带从同一 slot 副本独立、确定性 subtraction | 精确正/逆变换 + 多信号单/多线程集合等价 |
| `dsp/patched/ft8_decodevar.f90` | WSJT-X Improved 3.0.2 `lib/ft8var/ft8_decodevar.f90` | cycle 2/3 scratch 改为每线程；A8 使用确定性 owner、barrier 和 atomic gate snapshot | 消除共享 slot/cycle/A8 竞态 | 精确正/逆变换 + team/A8/cycle 并发回归 |
| `dsp/patched/ft8_downsamplevar.f90` | WSJT-X Improved 3.0.2 `lib/ft8var/ft8_downsamplevar.f90` | saved FFT cache `cxx` 设为 `THREADPRIVATE` | 防止各频带下采样缓存互相覆盖 | 精确正/逆变换 + 重复并发 region stress |
| `dsp/patched/ft8apsetvar.f90` | WSJT-X Improved 3.0.2 `lib/ft8var/ft8apsetvar.f90` | 每请求清零并无条件重建 AP masks | 防止 call/grid/AP 上下文跨请求泄漏 | 精确正/逆变换 + 同 CDLL 上下文切换回归 |

七个副本禁止增加登记外差异；回归会验证每项替换恰好一次、逆替换后与
vendor byte-identical，并另行验证完整 vendor tree digest。FFTW plan cache
与 DSP Worker 同寿命，在进程退出时由操作系统统一回收。

## 编码约定

- Python：asyncio；硬件 I/O 一律 `asyncio.to_thread`；类型标注；Google 风格 docstring。
- Fortran shim：普通 subroutine + `bind(C)` 命名；不改 wsjtx 原有源码逻辑。
- 前端：无构建步骤的 vanilla JS，`static/` 下模块化；`index.html` 无内联 JS 逻辑。**例外**：桌面客户端 `desktop/ft8web/` 是 Vite + React 构建（`npm run build` → gitignore 的 `dist/`），不可改为 vanilla JS。
- 每次代码变更同步 SDD 对应章节 + `SDD/14-version-history.md`（见 sdd-guardian skill）。
