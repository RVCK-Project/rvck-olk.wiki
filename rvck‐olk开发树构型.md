rvck-olk/OLK-6.6 分支 fork 自 [openeuler/kernel](https://gitee.com/openeuler/kernel)，开发树构型类似披萨，采用定期 rebase 的方式维护。

git log 顶部是 rvck-olk 合入的 riscv 支持补丁，下方的基线是动态滚动的 [openeuler/kernel OLK-6.6](https://gitee.com/openeuler/kernel/tree/OLK-6.6/) 分支。如图所示：

![image](https://github.com/user-attachments/assets/7a67c244-0412-4788-9dc0-ab42de816d54)

这就意味着，rvck-olk 开发树是动态基线，所以会定期 rebase 所有 riscv 补丁。新合并的补丁最终会出现在顶部的合并区。开发者无需关心补丁合并后的 rebase 问题。
