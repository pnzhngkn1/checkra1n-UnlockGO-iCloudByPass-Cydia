# checkra1n 0.12.4越狱后，使用UnlockGo绕id激活导致Loader 报 `check_snapshot_error_code: General` 的根因与修复

> 设备：iPhone 5s（iPhone6,1）/ iOS 12.5.8（16H88）；
> 越狱：爱思提供的checkra1n 0.12.4；
> 触发条件：使用UnlockGo绕过iCloud激活锁

---

## 摘要

这个报错**不是 APFS 快照缺失**，也不是 A7 / Linux / iOS 12.5.8 的兼容性问题。

`check_snapshot_error_code: General` 是 Loader 应用自己拼接的通用错误：

- 前半段 `check_snapshot_error_code` 来自 Loader 的本地化键；
- 后半段 `General` 对应 Loader 内部的 `general_error`（结果码 `1`）；
- Loader 在两种情况下都会显示它：
  1. `loaderd` 的快照检查函数真的返回了 `1`（仅当 `stat("/binpack/mnt")` 或 `stat(rootfs 的 SystemVersion.plist)` 失败）；
  2. **Loader 收到的 XPC 回复不是字典（即 XPC 错误 / 服务没有回复）**，此时 Loader 直接把结果当作 `1`。

本机实测：快照 `orig-fs` 存在、可挂载，快照与 rootfs 的 `SystemVersion.plist` 完全一致，检查本应返回 `0`；真正的问题是 **`com.apple.checkra1n.loaderd` 这个 XPC 服务在点击安装时没有被正常拉起 / 已不在服务**。`launchd` 记录它上次退出原因是 `JETSAM_REASON_MEMORY_IDLE_EXIT`（SIGKILL，状态 `-9`），且没有为用户的请求成功重新拉起。

修复方法：进ssh先让服务恢复运行，再重新打开checkra1n点击安装，Cydia 即完整安装。

---

## 环境与症状

- iPhone 5s（A7），iOS 12.5.8，已通过 SSH 获得 root。
- 打开官方 Loader（桌面上的checkra1n），点击 “Install Cydia”，弹出：

  ```
  check_snapshot_error_code: General
  ```

- 尝试 SSH 手动装 Cydia 时发现没有 `apt`、`dpkg`，`/var/lib/dpkg`、`/etc/apt` 也不存在（bootstrap 尚未安装，符合预期）。
- `checkra1n.dmg`、`/binpack`、`/private/var/binpack`、Loader 缓存等均存在。

---

## 排查过程（可略）

1. **确认设备状态**
   - rootfs 为 APFS `union` 可写挂载；
   - `/binpack`（来自 checkra1nfs 镜像）与 `/private/var/binpack`（loaderfs 镜像）均已挂载；
   - `/var/lib/dpkg`、`/etc/apt`、`/.bootstrapped` 均不存在 → bootstrap 确实未安装。

2. **取回并静态分析官方二进制**
   - `loader`（127,504 B，arm64，Loader 1.0.1，bundle id `kjc.loader`）
   - `/payload`（116,768 B，arm64，即 on-device `loaderd` / `checkra1nd`）
   - `/payload.dylib`（launchd 注入钩子）
   - `/private/var/checkra1n.dmg`（zlib/UDIF 的 `checkra1nfs` HFSX 镜像）

3. **定位错误字符串与结果码映射**
   - 在 `loader` 中定位 `check_snapshot_error_code`、`%@: %@`、`general_error` 与结果码查表；
   - 在 `payload` 中定位 `check_snapshot()`、`SBSnappy`、`fs_snapshot_list/mount`、`stat` 系列调用。

4. **实测快照检查**
   - 手动以只读方式挂载 `orig-fs`；
   - 对比快照内与 rootfs 的 `SystemVersion.plist`（完全一致）；
   - 结论：快照链路健康，`check_snapshot()` 应返回 `0`。

5. **检查 loaderd 服务状态**
   - `launchctl list`：`com.apple.checkra1n.loaderd` 的 PID 为 `-`，上次状态 `-9`；
   - `launchctl print`：`last exit reason = JETSAM_REASON_MEMORY_IDLE_EXIT`，`runs` 计数显示用户的点击并未成功触发新的服务实例。

6. **恢复服务后触发安装**
   - `launchctl start com.apple.checkra1n.loaderd`；
   - 通过 Loader 应用自身的 `-[RootViewController tryInstallBootstrap:]`（等价于点击 Install Cydia）触发流程；
   - 检查返回 `0`，下载、校验、解包、安装 275 个包，`/.bootstrapped` 创建，Cydia 图标出现。

---

## 根因详解（可略）

### 1. “General” 是 Loader 的结果码，不是 errno

在 `loader` 的结果码表中（`result + 1` 作为索引）：

| result | 本地化键 | 显示文本 / 行为 |
|---:|---|---|
| -1 | invalid_action | Invalid Action |
| 0 | success | 继续 `installBootstrap:` |
| **1** | **general_error** | **General** ← 本例 |
| 2 | device_already_bootstrapped | Device is already bootstrapped |
| 3 | mount_error | Unable to remount rootfs read-write |
| 4 | missing_bootstrap | Missing Bootstrap |
| 5 | bootstrap_extraction_error | Problem encountered extracting bootstrap. |
| 6 | invalid_dpkg_entry | Invalid dpkg entry detected. |
| 7 | error_in_status_file | Encountered an error in status file. |
| 8 | rootfs_restore_failed | Unable to restore rootfs. |
| 9 | bootstrap_signature_invalid | Bootstrap signature is invalid. |
| 10 | error_snapshot_missing | “Missing Snapshot”提示（Create / Abort） |
| 11 | error_ota | OTA is prestaged to rootfs… |
| 12 | error_connection | 连接 loaderd 失败 |

注意：**快照缺失是 10，快照挂载失败是 3，OTA 是 11** —— 都不会显示 `General`。这一点可以排除网上常见的“删快照 / 恢复系统”类猜测。

### 2. `check_snapshot()` 的真实逻辑

从 `payload` 反汇编还原（与开源 `sbingner/snappy` 的 `SBSnappy` 行为一致）：

```c
int check_snapshot(void) {
    if (stat("/binpack/mnt", &st) != 0) {
        NSLog(@"Mount path is missing?!?");
        return 1;                             // → General
    }
    if (stat("/System/Library/CoreServices/SystemVersion.plist", &st) != 0) {
        NSLog(@"SystemVersion.plist is missing from rootfs?!?");
        return 1;                             // → General
    }

    SBSnappy *snappy = [SBSnappy snappyWithPath:@"/"];
    NSString *snap = [snappy firstSnapshot];
    if (!snap) {
        NSLog(@"Unable to find any snapshots on /");
        return 10;                            // → Missing Snapshot
    }

    if (![snappy mount:snap to:@"/binpack/mnt"]) {
        NSLog(@"Unable to mount snapshot %@ to compare SystemVersion", snap);
        return 3;                             // → mount_error
    }

    if (stat("/binpack/mnt/System/Library/CoreServices/SystemVersion.plist", &st) != 0) {
        NSLog(@"SystemVersion.plist is missing from snapshot?!?");
        return 3;
    }

    BOOL same = [[NSFileManager defaultManager]
        contentsEqualAtPath:@"/System/Library/CoreServices/SystemVersion.plist"
                    andPath:@"/binpack/mnt/System/Library/CoreServices/SystemVersion.plist"];

    int result = same ? 0 : 11;               // 0 成功 / 11 OTA
    unmount("/binpack/mnt", 0);
    NSLog(@"check_snapshot result: %d", result);
    return result;
}
```

也就是说，只有当 `/binpack/mnt` 或 rootfs 的 `SystemVersion.plist` **stat 失败**时，才会由 loaderd 返回 `1`。

### 3. 第二条路径：XPC 回复不是字典 → 同样变成 1

Loader 的 XPC 回复处理器（`_sendGenericRequestWithMessage:completionHandler:` 内部）逻辑为：

```objc
if (xpc_get_type(reply) != _xpc_type_dictionary) {
    [self disconnect];
    completionHandler(1);          // general_error → "General"
} else {
    uint64_t result = xpc_dictionary_get_uint64(reply, "result");
    completionHandler(result);
}
```

`-[LoaderdClient connect]` 只负责创建 Mach 服务连接并 `resume`，**不会检查服务是否真的在运行**。因此当 `com.apple.checkra1n.loaderd` 不可用、崩溃、未回复或被拒绝时，Loader 收到的就是一个 XPC error 对象，最终显示 `General`。

### 4. 本机的实际触发点

- 手动验证：`stat("/binpack/mnt")`、`stat(rootfs SystemVersion.plist)` 均成功；快照 `orig-fs` 可挂载；快照与 rootfs 的 `SystemVersion.plist` 内容一致。→ 排除第 2 节的 stat 失败路径。
- `launchctl` 证据：
  - 报错后、修复前：`com.apple.checkra1n.loaderd` 的 PID 为 `-`，状态 `-9`；
  - `launchctl print system/com.apple.checkra1n.loaderd`：
    ```
    state = running (修复后)
    runs = 2            # 开机 1 次 + 手动启动 1 次
    last exit reason = JETSAM_REASON_MEMORY_IDLE_EXIT
    ```
  - `runs` 计数说明用户点击安装时 launchd 未能成功拉起新实例。
- 该机仅 1 GB RAM，报错时间附近存在 JetsamEvent，内存压力与 “idle exit” 记录吻合。

**更准确的表述：** 报错文本的产生路径和“检查返回 0”都被二进制与实测确认；“loaderd 服务不可用”有 launchd 状态记录支持。唯一未能直接抓到的是事发瞬间 loaderd 的 stderr（launchd 未保留该 job 日志），因此这是“证据支持的最可能路径”，而不是逐字日志实证。可以确定的是：**快照与 binpack 本身没有问题，问题在 XPC 服务可用性。**

### 5. 已排除的其他可能

| 猜测 | 结论 |
|---|---|
| APFS 快照缺失 | 排除。`orig-fs` 存在、可挂载，内容匹配；缺失应显示 “Missing Snapshot”（10） |
| 快照挂载失败 | 排除。手动挂载成功；对应结果码应为 3 |
| binpack 损坏 / 被篡改 | 排除。设备上的 `checkra1n.dmg` SHA-256 为 `05093e26…`，与官方 0.12.4 一致 |
| Loader 被重签 / 完整性校验失败 | 排除。Loader 的 cdhash 与 loaderd 内置白名单 `aa9ddae2…` 一致 |
| A7 / Linux / iOS 12.5.8 兼容性 | 不是本错误的原因。越狱本身已成功启动（SSH、`/binpack`、dropbear 均正常）；0.12.4 官方确实标注 Linux 版不支持 A7，但那是另一个层面的问题 |
| 网络 / 软件源 | 独立问题。手机一度离线导致 Loader 拉不到 `config.json`（`_config == nil`），但离线不会产生 `check_snapshot_error_code`；网络恢复后安装正常 |

---

## 修复步骤（重要）

> 前提：设备当前处于 checkra1n 越狱状态（半系留，重启后必须先重新运行 checkra1n），并已通过 SSH 获得 root。

### 第 1 步：确认快照与 binpack 健康（只读检查）

```sh
mount | grep -E 'binpack|disk0s1s1'
# 期望能看到 /binpack 与 /private/var/binpack

stat /binpack/mnt
stat /System/Library/CoreServices/SystemVersion.plist
# 两者都应成功
```

可选：手动挂载快照做比对（只读、可逆）

```sh
mkdir -p /private/var/tmp/snaptest
mount_apfs -s orig-fs /dev/disk0s1s1 /private/var/tmp/snaptest
cat /private/var/tmp/snaptest/System/Library/CoreServices/SystemVersion.plist
cat /System/Library/CoreServices/SystemVersion.plist
umount /private/var/tmp/snaptest
rmdir /private/var/tmp/snaptest
```

两份内容应一致（这意味着 `check_snapshot` 会返回 0）。

### 第 2 步：确认 / 恢复 loaderd 服务

```sh
launchctl list | grep -i checkra1n
# 关注 com.apple.checkra1n.loaderd 的 PID 是否为 "-"

launchctl print system/com.apple.checkra1n.loaderd
# 关注 state / pid / last exit reason

launchctl start com.apple.checkra1n.loaderd
sleep 1
ps aux | grep checkra1nd
# 应能看到 /payload 以 checkra1nd 身份运行
```

### 第 3 步：正常安装Cydia

- 打开 Loader，点击 “Install Cydia”（若已装过一次则显示 “Reinstall Cydia”）。
- 或者（高级/自动化，仅用于调试）：在 Loader 进程内调用其自身方法，效果等同点击：

  ```javascript
  // cycript 注入 Loader 进程后执行
  var top = [[[[UIApplication sharedApplication] keyWindow]
              rootViewController] topViewController];
  var bs = [[top valueForKey:@"config"] valueForKey:@"bootstraps"];
  var cydia = [bs objectAtIndex:0];
  [top performSelectorOnMainThread:@selector(tryInstallBootstrap:)
                        withObject:cydia
                     waitUntilDone:NO];
  ```

  > 注意：这是内部调试手段，普通用户直接点 UI 即可；不同版本的方法名/结构可能变化。

- Loader 会下载并校验官方 bootstrap（core + cydia 两个 tar），随后由 loaderd 解包安装。

### 第 4 步：验证

```sh
ls -la /.bootstrapped
ls -la /Applications/Cydia.app/Cydia
export PATH=/usr/bin:/bin:/usr/sbin:/sbin
dpkg --version
dpkg -l | grep -c '^ii'
dpkg -s cydia | grep -E 'Status|Version'
apt-get check
apt-get update      # 可选，验证软件源
ps aux | grep 'Cydia.app/Cydia' | grep -v grep
```

---

## 实际修复结果（本机）

- **Cydia 1.1.36**：`install ok installed`，进程运行中，无崩溃日志。
- **bootstrap**：275 个包（`ii`），包括 `dpkg 1.19.7-2`、`apt 1.8.2.2-1`、`cydia`、`uikittools`、`com.bingner.snappy` 等。
- **`apt-get check`**：返回 0，依赖树健康。
- **`apt-get -s -f install`**：0 个损坏包。
- **`apt-get -s --reinstall uikittools`**：可正确解析 `1.1.20-1 → 1.1.23-1`，说明源与依赖解析正常。
- **`apt-get update`**：成功拉取约 4.8 MB 索引（Bingner / BigBoss / ModMyi / ZodTTD / Chariz；Dynastic 因未签名被忽略，不致命）。
- **越狱环境**：rootfs `union` 可写、`/binpack` 与 `/private/var/binpack` 挂载正常、dropbear SSH 正常、`checkra1nd` / `loaderd` 在 launchd 中。
- 未删除快照、未修改系统卷、未替换系统文件、未重启。

`dpkg -C` 可能提示大量 “missing md5sums control file”。这是 Elucubratus/bootstrap tar 不含 md5sums 的常见无害现象；判断是否真的损坏应以 `apt-get check` / `dpkg --audit` 的实际报错为准。

---

## 复发时的处理

若未来执行 “Reinstall Cydia” 或 “Restore System” 时再次出现：

```
check_snapshot_error_code: General
```

优先按顺序检查：

1. `mount | grep binpack` —— `/binpack` 是否挂载；
2. `stat /binpack/mnt` —— 挂载点是否存在；
3. `launchctl list | grep -i checkra1n` —— `com.apple.checkra1n.loaderd` 是否在运行；
4. `launchctl print system/com.apple.checkra1n.loaderd` —— 看 `last exit reason`（若为 `JETSAM_REASON_MEMORY_IDLE_EXIT`，就是本文的情况）；
5. 执行 `launchctl start com.apple.checkra1n.loaderd` 后再试。

低内存设备（1 GB RAM 的 iPhone 5s 等）在后台应用较多、内存压力大时，容易触发 XPC 服务被 jetsam idle-exit；这属于 checkra1n / launchd 的运行态问题，不是快照损坏。安装完成、`/.bootstrapped` 存在后，日常使用不再依赖这一安装步骤。

---

## 附录：关键文件与校验值

| 文件 | 说明 |
|---|---|
| `/private/var/binpack/Applications/loader.app/loader` | Loader 1.0.1，arm64，127,504 B |
| `/payload` | on-device `loaderd` / `checkra1nd`，116,768 B |
| `/payload.dylib` | launchd 注入钩子，52,608 B |
| `/private/var/checkra1n.dmg` | checkra1nfs binpack，5,209,403 B，SHA-256 `05093e265f08aa678a93e9193d69df86892bd4e815b5301acc4d2dd7b6830388`（与官方 0.12.4 一致） |
| `/private/var/tmp/.opt/com.apple.checkra1nd.plist` | launchd job：label `com.apple.checkra1n.loaderd`，Program `/payload`，参数 `checkra1nd`，`MachServices = com.apple.checkra1n.loaderd` |

Loader 客户端完整性白名单（loaderd 内硬编码）中的 `aa9ddae217aeff1bb29a73f3b78af3b19353642e`，对应官方 Loader 二进制的 CodeDirectory（SHA-256）前 20 字节；本机 Loader 与之匹配。

---

## 免责声明 / 适用性

- 本文基于 checkra1n 0.12.4 / Loader 1.0.1 的官方二进制反汇编与实测，不同版本的结果码表、方法名、路径可能不同。
- `check_snapshot_error_code: General` 在 0.12.4 下至少有两条产生路径：`/binpack/mnt`/rootfs `SystemVersion.plist` 的 stat 失败，以及 XPC 回复异常。请先用上面的命令区分，不要直接删快照或恢复系统。
- checkra1n 是半系留越狱：重启后必须先重新运行 checkra1n 进入越狱状态，`loaderd` 与 `/binpack` 才会存在。
- 文章内容和实际操作均由DeepSeek-V4.1-Flash-1017大模型实现，请谨慎采用AI生成内容