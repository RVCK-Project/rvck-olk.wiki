## rvck-olk 的分支

rvck-olk 维护两个分支，OLK-6.6 和 OLK-next

### OLK-6.6

开发分支。

- 通常情况下新的开发都在 OLK-6.6 分支上进行。
- 该分支的基线是 openeuler/kernel OLK-6.6 的近期的 tag，如 6.6.0-77.0.0。
- 该分支定期 rebase 升级至更新的 tag，如 6.6.0-78.0.0。

### OLK-next

滚动分支。

- 该分支用来进行滚动升级验证，解决 rebase 时产生的冲突。
- 基线是 openeuler/kernel OLK-6.6 最新的提交。
- 维护中遇到冲突会等待解决后恢复滚动状态。
- 解决 rebase 冲突的 PR 提交至该分支。

## rvck-olk 的 tag

rvck-olk 每次 rebase 升级时，会对 OLK-6.6 分支打标签进行维护，目的是留存当前的开发树状态，保存 git log 历史，以便未来需要时进行问题追溯。

rvck-olk 的标签格式为：

```
rvck-backup-${TAG}
```

其中 TAG 为打标签时，开发分支的基线（openeuler/kernel OLK-6.6）的 tag，如 `rvck-backup-6.6.0-77.0.0`。

rvck-olk 标签的附注内容描述了该标签提交时的分支状态，示例如下：

```
$ git show rvck-backup-6.6.0-77.0.0
tag rvck-backup-6.6.0-77.0.0
Tagger: Mingzheng Xing <xingmingzheng@iscas.ac.cn>
Date:   Sat Apr 5 12:05:31 2025 +0800

rebase: 6.6.0-77.0.0

RISC-V: Remove unnecessary include from compat.h (#30)
KVM AIA: Enable HW_ACCL (#23)
spacemit k1 dts/clk/reset/pinctrl/gpio/uart support (#18)
Enable ROCm-related kernel configs and update openeuler_defconfig (#20)
kconfig: enable zstd-compressed firmware support (#16)
sg2042: riscv: dts: Add cache info for SG2042 (#13)
kconfig: fix kernel-mode FPU support (#9)
Resolve Conflict in RISC-V AIA driver backport (#6)
AIA backport (#2)
sg2042 fix KUnit Error (#4)
th1520 support
sg2042 support
OLK-6.6: 6.6.0-77.0.0
```
