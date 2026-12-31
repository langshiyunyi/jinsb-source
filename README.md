# 大飞 jinsb 源

在 jinsb 的 Sources 里添加（不要加到 Sileo）：

https://raw.githubusercontent.com/langshiyunyi/jinsb-source/main/repo.json

## Fluidity

调整 App 打开、关闭速度，以及回弹、文件夹、锁屏、亮屏和多任务动画。
基于 RomashkaTea/Fluidity 与 Hoangdus/Speedster（均为 GPL-3.0）。
原项目：https://github.com/RomashkaTea/Fluidity

jinsb 移植使用 SpringBoard hook，不包含 Fluidity 原项目的内核 RemoteCall。设置在 SpringBoard 下次写入动画参数时生效，不覆盖 App 进程内的下拉手势或主屏幕翻页手感，也不会立即改写已创建的动画对象。
改动日期：2026-12-31。
