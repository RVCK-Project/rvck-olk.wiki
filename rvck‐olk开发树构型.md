OLK-6.6 分支 fork 自 openEuler，开发树构型类似披萨。

git log 顶部是连续不断合入的 riscv 厂商支持补丁，下方是定期滚动的欧拉内核 6.6 分支。如图所示：

![image](https://github.com/user-attachments/assets/7a67c244-0412-4788-9dc0-ab42de816d54)

这就意味着，我们开发树的基每周都在变化，所以要定期rebase所有riscv补丁。而您的补丁最终会出现在顶部的合并区。

开发者无需关心补丁合并后的 rebase 问题，我们一定合并了您的补丁后，后期会自行 rebase。
