### 代码审核流程
 - gitlab 提交后出发runner, 提交merge. 审核merge时候可以看到runner是否通过.
 - gerrit 可以配置强制通过自动测试之后进行code review, 之后才能merge

### 总结
 - gitlab runner更方便, gerrit配置jenkins也可以实现但是限于单机(可能未做深入尝试)
 - gitlab 审核流程简单, 适合小规模团队
 - gerrit审核流程很强硬, review角色也可以配置, 在更大团队明显更适合
