# 【验收文档】Nexu 客户端

## 一、验收地址

https://desktop-releases.nexu.io/test/Nexu-arm64.dmg


## 二、问题优先级定义

| 优先级 | 描述 |
|--------|------|
| 🔴 P0 — 主链路 Bug | 影响核心功能或主流程运行，不修复则无法完成关键任务。必须在上线前修复。例如：工作流无法运行、积分扣除错误、模板发布失败等 |
| 🟠 P1 — 高优先级问题 | 对重要功能造成明显影响，不会完全阻断主流程，但严重影响用户体验或业务数据。需在下一次上线前解决。例如：某些工具无法调用、节点配置错误导致部分结果缺失、关键页面加载异常 |
| 🟡 P2 — 中优先级问题 | 功能存在瑕疵，但有替代方案且不影响主要流程。可排入后续迭代修复。例如：文案错误、UI 样式错位、非关键功能（如排序、搜索过滤）异常 |
| 🟢 P3 — 低优先级问题 | 轻微影响或纯视觉问题。未来迭代中按优先级合并处理即可。例如：对齐问题、颜色不一致、动效不流畅、小概率边界情况 |


## 三、验收功能

（待填写）


## 四、验收记录

| 问题描述 | 类型 | 截图 | 优先级 | 跟进人 | 修复进度 | 设计稿截图 | 反馈者 | 模块 | 父记录 | 创建人 | 父记录 2 | 分类 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 启动客户端后，飞书 channels 接口需要 2 分钟才能返回内容 |  | img_v3_02vt_01fcbc41-e0eb-49a4-aa58-fa9fc93adb4g.jpg | P0 | 韩沅锡 | 已上线 |  |  |  |  | 杨瑾龙 |  |  |
| 下载的文件名称最好是 nexu-simplest-openclaw-desktop.*.latest.arm64.dmg 等，因为 |  |  | P1 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 首页：那个核心的 nexu = next to/ you ，在首页可以体现出来这个意思 | 需求 |  | P1 | 王成龙 | 待修复 |  |  |  |  | 黄巍 |  |  |
| 飞书 channel 连接超时 |  | image.png | P0 | 韩沅锡 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 首次安装打开后，会闪两个页面才进入到欢迎页 |  | Screenshot 2026-03-18 at 10.41.57.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 语言切换无效 |  | iShot_2026-03-18_10.43.26.mp4 | P1 | 唐其远 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 应用会弹 2 个额外的 exec |  | 20260318104356_rec_.mp4 | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| Skill 安装不了一直闪禁用 icon |  | 录屏2026-03-18 10.46.03.mov | P1 | 张弛 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 能够支持快速配置供应商 provider | 需求 | image.png | P1 | 席瑞 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 支持快捷键打开 nexu 桌面端 | 需求 |  | P2 | 杨瑾龙 | 待修复 |  |  |  |  | 黄巍 |  |  |
| 退出登录之后，没办法回到选择「登录」和「BYOK」的那个页面了 |  | image.png | P1 | 杨瑾龙 | 暂不修复 |  |  |  |  | 黄巍 |  |  |
| 左侧栏折叠后账户信息退出登录展示不全 |  | image.png | P1 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 登录页面 Nexu icon 看不见，中英文混乱展示 |  | image.png | P2 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 这个 star 是不是高亮一些 | 需求 | image.png | P2 | 唐其远 | 待修复 |  |  |  |  | 黄巍 |  |  |
| 没配置模型，这里就显示 claude sonnet 45，而且没配置模型也没登录应该提示他去配置模型，这个应该是一个阻断式的操作吧？ | Bug | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 多语言在各种 skills 页面没有很好的支持 |  | image.png | P1 | 张弛 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 这个样式 padding 有问题 |  | image.png | P2 | 张弛 | 不是问题 |  |  |  |  | 黄巍 |  |  |
| 登录注册页还是原本的样式，左侧栏应该是和欢迎页一样的 |  | Screenshot 2026-03-18 at 10.51.14.png | P1 | 杨瑾龙 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 这里的样式左上角可以参考 openai altas 或者 codex 优化一下 |  | image.png,image.png,image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 会自动开两个桌面应用 | Bug | Screenshot 2026-03-18 at 10.52.18.png | P0 | 韩沅锡 | 修复中 |  |  |  |  | 孙庆雨 |  |  |
| 无法通过谷歌登录成功 |  | Screenshot 2026-03-18 at 10.53.01.png | P0 | 陈哲 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 首次进入应该是注册，而不是登录 |  | Screenshot 2026-03-18 at 10.54.34.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 登录成功的页面可以5秒后自动关闭 |  | Screenshot 2026-03-18 at 10.55.33.png | P1 | 杨瑾龙 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| skill没有办法成功安装 | Bug | iShot_2026-03-18_10.57.53.mp4 | P0 | 张弛 | 已修复可验收 |  |  |  |  | 孙庆雨 |  |  |
| 没有直接安装好飞书的skill |  | iShot_2026-03-18_10.57.53.mp4 | P0 | 张弛 | 不是问题 |  |  |  |  | 孙庆雨 |  |  |
| 期望内置一批skill：代码： claude code skill coding-agent — 委托 Codex/Claude Code 完成复杂编程任务 github — GitHub issues、PR、CI 操作 gh-issues — 批量处理 GitHub issues，自动开 PR 内容营销自动化： 搜 ：brave 读：article  写：能返回md即可 图：banana 2 音频：listenhub skill 视频：liblibtv skill 电商 图 视频 基础skill clawhub — 从 ClawHub 搜索/安装新 skill find-skills — 帮你找合适的 skill skill-creator — 创建或改进 skill skill-vetter — 安装新 skill 前的安全审查 | 需求 |  | P0 | 张弛 | 已修复可验收 |  |  |  |  | 孙庆雨 |  |  |
| 可以支持一下把硅基流动、ppio、openrouter 等一些主流的供应商，还有 minimax、kimi、glm 给配上，到时候更有宣发效果 | 需求 | image.png | P1 | 席瑞 | 修复中 |  |  |  |  | 黄巍 |  |  |
| 放大缩小的时候一直闪着掉帧 | Bug | iShot_2026-03-18_11.00.01.mp4 | P2 | 韩沅锡 | 待修复 |  |  |  |  | 孙庆雨 |  |  |
| 换头像成功提示请输出全名 |  | image.png | P1 | 席瑞 | 暂不修复 |  |  |  |  | 尚欣雨 |  |  |
| 编辑用户名保存成功时间太久了 |  | image.png | P1 | 席瑞 | 不是问题 |  |  |  |  | 尚欣雨 |  |  |
| 登录之后跳转的是 测试环境把，然后点击登录之后 404 了  |  | 20260318110533_rec_.mp4,image.png,img_v3_02vt_e9717996-327e-4d38-9720-432cd657bfcg.jpg | P0 | 陈哲 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 跳转链接一开始跳的是github/refly/nexu，然后自动变成了nexu-io/nexu | Bug | Screenshot 2026-03-18 at 11.03.13.png | P2 | 杨瑾龙 | 修复中 |  |  |  |  | 孙庆雨 |  |  |
| 点击隐私协议和用户条款，直接进工作台了 |  |  | P0 | 唐其远 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 支持 openrouter 的 custom apikey 的时候，多加了一个 / 就导致 404 了，应该提前检查一下，搞个正则识别一下，提取关键的就行，方便用户使用 |  | image.png | P0 | 席瑞 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 初始状态没有快捷操作，直接展示channel | Bug | Screenshot 2026-03-18 at 11.08.02.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 点击配置 Bot，跳转到设置 tab 了 | Bug | 录屏2026-03-18 11.08.35.mov | P0 | 杨瑾龙 | 已修复可验收 |  |  |  |  | 黄巍 |  |  |
| 这里两个 enable 的状态有点迷，需要设计一下，应该只能有一个 enable？ |  | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 模型分为已启动和未启动 |  | Screenshot 2026-03-18 at 11.10.25.png | P1 | 杨瑾龙 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 登录失败，不知道什么原因 |  | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 通过谷歌邮箱账号登录失败，显示 error=state_mismatch + 404 not found |  | 截屏2026-03-18 11.15.14.png | P0 | 陈哲 | 已上线 |  |  |  |  | 李林芯 |  |  |
| 有两个 Sonnet 4.5 |  | image.png | P1 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| landing页面nexu图标几乎被background color覆盖 - 看不清brand icon |  | 截屏2026-03-18 11.10.50.png | P1 | 杨瑾龙 | 已上线 |  |  |  |  | 李林芯 |  |  |
| 无法链接飞书 |  | Screenshot 2026-03-18 at 11.14.28.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 打开的 bot 没有输入框，通过那个  chat in feishu 打开的 |  | image.png,image.png | P0 | 杨瑾龙 | 不是问题 |  |  |  |  | 李林芯 |  |  |
| 先 BYOK，再尝试登录，提示 Failed to register device |  | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 陈哲 |  |  |
| 啦 bot 进群之后不回复消息 |  | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 尝试在github上star，页面打开后显示404 not found | Bug | 截屏2026-03-18 11.21.09.png,截屏2026-03-18 11.21.04.png | P0 |  | 不是问题 |  |  |  |  | 李林芯 |  |  |
| 技能没办法安装 | Bug | image.png | P0 | 张弛 | 已修复可验收 |  |  |  |  | 李林芯 |  |  |
| nexu在ios桌面启动台， 图标比系统其他 app 大一圈,在启动台里会显得突兀 | 需求 | 截屏2026-03-18 11.24.08.png | P2 | 陈哲 | 待修复 |  |  |  |  | 李林芯 |  |  |
| 整体用户使用的动线目前还不清晰，没有一条唯一操作动线，导致使用门槛高 | 需求 | image.png | P0 | 孙庆雨 | 转需求 |  |  |  |  | 黄巍 |  |  |
| 无法抵达飞书教程doc，点击配置飞书的文档 404 了 https://docs.nexu.ai/channels/feishu | Bug | 截屏2026-03-18 11.34.58.png | P2 | 陈哲 | 已上线 |  |  |  |  | 李林芯 |  |  |
| 没有忘记密码入口 | 需求 | image.png | P2 | 唐其远 | 待修复 |  |  |  |  | 李林芯 |  |  |
| 首页或者 dashboard 页面，可以支持一个 chat with nexu 官方 bot，然后引导进群提问，然后把官方文档都装上 | 需求 | image.png | P1 | 孙庆雨 | 待修复 |  |  |  |  | 黄巍 |  |  |
| 缺乏进群的入口，各种进群 | 需求 |  | P1 | 孙庆雨 | 待修复 |  |  |  |  | 黄巍 |  |  |
| custom 模型配置后会默认 enable 所有 model，导致：1. 用户看不到最下面还有一个保存按钮；2. 选择模型时很难找到 |  | image.png,image.png | P1 | 杨瑾龙 | 已上线 |  |  |  |  | 刘毅 |  |  |
| POST /api/internal/sessions/sync-feishu 慢请求 | Bug |  | P2 | 韩沅锡 | 已上线 |  |  |  |  | 韩沅锡 |  |  |
| 退出后重新登录，登录显示log-in failed，原因是什么？密码问题？还是账号不存在》 |  | 截屏2026-03-18 14.05.23.png,截屏2026-03-18 14.05.23.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 李林芯 |  |  |
| 我注册成功并且完成登录，之后我退出登录，用邮箱密码再次登录时出现邮箱验证未验证的提示。 |  | image.png | P0 |  | 已上线 |  |  |  |  | 蔡琪玲 |  |  |
| 提示弹跳出来的窗口目前只有中文 |  | 截屏2026-03-18 14.21.29.png | P2 | 杨瑾龙 | 暂不修复 |  |  |  |  | 李林芯 |  |  |
| channel 和 conversations 的状态不一致 |  | image.png | P0 | 韩沅锡 | 已上线 |  |  |  |  | 韩沅锡 |  |  |
| 未登录状态展示模型 Claude Sonnet 4.5，选择模型&key 默认展示的也是 Claude Sonnet 4.5，点击后无匹配模型 | Bug | image.png | P2 |  | 不是问题 |  |  |  |  | 尚欣雨 |  |  |
| 连接飞书后，与nexu机器人对话失败 |  | 截屏2026-03-18 14.53.46.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 李林芯 |  |  |
| discord 连接授权，产生对话后，桌面端没做信息同步 |  | image.png | P2 |  | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 账号已注册，重新打开桌面端却登录失败 |  | 截屏2026-03-18 15.07.04.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 李林芯 |  |  |
| 查看slack文档教程，页面跳转失败 | Bug | 截屏2026-03-18 15.11.44.png | P1 | 唐其远 | 已修复待合并 |  |  |  |  | 李林芯 |  |  |
| 退出登录之后，没办法回到选择「登录」和「BYOK」的那个页面了, 直接回到这个页面 |  | image.png | P1 |  | 暂不修复 |  |  |  |  | 唐其远 |  |  |
| Discord LLM request timed out. | Bug | image.png | P2 |  | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| 配置了key不会再显示 |  | image.png | P2 | 席瑞 | 不是问题 |  |  |  |  | 张弛 |  |  |
| 模型启用按钮看不懂 |  | image.png | P0 | 孙庆雨,杨瑾龙 | 已上线 |  |  |  |  | 张弛 |  |  |
| 去飞书对话，切回桌面端白屏 loading 后到登录页面了（实际上已经登录了） |  | image.png,image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 模型名称不对等 |  | image.png,image.png | P0 | 席瑞,张弛 | 已上线 |  |  |  |  | 张弛 |  |  |
| cmd+r 会刷新，显示启动本地服务，线上应该禁用这个 | 需求 | image.png,image.png | P0 | 韩沅锡 | 修复中 |  |  |  |  | 黄巍 |  |  |
| 看不出来登录的哪个账户 |  | image.png | P2 | 杨瑾龙 | 暂不修复 |  |  |  |  | 尚欣雨 |  |  |
| 自己配置的模型名称不一致 |  | image.png,image.png | P2 | 席瑞 | 已上线 |  |  |  |  | 张弛 |  |  |
| 多个 channel，只展示了最新配置的 channel 聊天入口，没办法切换到之前的 channel |  | image.png | P1 | 孙庆雨 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| Nexu 退出登录后飞书找不到可用模型，再次登录后还是找不到，对话无响应了 |  | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| Nexu 退出登录后 Discord 还是可以正常通信 |  | image.png,image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 自定义的模型，key 丢失了，保存之后 |  | image.png | P0 | 席瑞 | 不是问题 |  |  |  |  | 黄巍 |  |  |
| 更新版本后，对话记录丢失 |  |  | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 覆盖安装，加载登录入口时间很久加载不出来 |  | image.png | P0 | 韩沅锡 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 国际化文案缺失 |  | image.png | P1 | 席瑞 | 已上线 |  |  |  |  | 刘毅 |  |  |
| 飞书 channel icon 展示、名称展示的是 web，改成飞书 | Bug | image.png | P1 | 席瑞 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| soul等文件的调试（开头欢英语） | 需求 |  | P1 | 孙庆雨 | 待修复 |  |  |  |  | 孙庆雨 |  |  |
| Skill 安装有延迟，需要点击 Install 多次才能安装成功 | Bug | nexu-logs-AmyMacBook-Pro-2026-03-23.tar.gz | P0 | 张弛 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| 桌面端退出后再次进入，已安装技能展示不对，Install tab 下 Skill 列表空了 | Bug | image.png,image.png | P0 | 张弛 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 一进来这几个渠道都在 loading |  | image.png,image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 校验一个 api key，切换到其他 tab 全部都展示密钥无效 HTTP 401，保存成功 | Bug | image.png | P1 | 席瑞 | 修复中 |  |  |  |  | 尚欣雨 |  |  |
| 改为自动检测可用端口的策略 | 需求 |  | P0 | 韩沅锡 | 修复中 |  |  |  |  | 韩沅锡 |  |  |
| 已经配置好的channel点击断开链接，会没有响应几秒钟，缺少loading |  |  | P1 | 杨瑾龙 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 启动时有时候 web 组件启动失败，和 antigravity的端口冲突了 | Bug |  | P0 | 韩沅锡 | 修复中 |  |  |  |  | 杨瑾龙 |  |  |
| 每次重启 Nexu 客户端，再次会话会有一段时间的延迟 |  |  | P1 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 覆盖安装后失败 |  |  | P2 |  | 已上线 |  |  |  |  | 杨瑾龙 |  |  |
| 模型太多，更新配置、删除按钮位置太靠下，要滑动很久才到底 |  | 录屏2026-03-19 12.32.01.mov | P1 | 孙庆雨,范桢 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 客户端切换模型没有生效，需要用命令行切换才生效 | Bug | image.png,image.png | P0 | 席瑞 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 退出登录后，当前模型没有 Claude 系列，展示的还是退出登录之前的 | Bug | image.png | P0 | 席瑞 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 配置 Gmail Maton API Key 重启 gateway 机器人不能正常回复长时间不响应 |  | image.png,image.png | P0 | 席瑞 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 配置了飞书之后，没有对话，实际已经发起了，左侧没有会话 |  | image.png | P0 | 唐其远 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 没办法支持读图 | Bug | image.png | P1 | 张弛 | 待修复 |  |  |  |  | 黄巍 |  |  |
| cmd/ctrl+w 不应该直接关闭应用，应该是缩小，除非是 cmd/ctrl+q，则弹出提示框提示可以关闭应用 |  | image.png | P2 | 韩沅锡 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 会时好时坏，就是有时候发消息不回 |  | img_v3_02vu_8412a907-aa79-4f7a-8c40-e66cbedadf2g.jpg | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 要发两次才会消息，稳定复现 |  | image.png | P0 | 韩沅锡 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 会话消息没统计到，实时会话，展示的还是创建会话的时间 |  | image.png | P0 | 唐其远 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| llm timeout 了 | Bug | image.png | P0 | 陈哲 | 待修复 |  |  |  |  | 黄巍 |  |  |
| bot出现问题时，用程序兜底回复：🤖 抱歉，我暂时无法处理你的请求。请稍后重试，或联系工作人员获取支持：https://docs.nexu.io/zh/guide/contact | 需求 |  | P1 | 韩沅锡 | 待修复 |  |  |  |  | 孙庆雨 |  |  |
| 权限缺失等可识别的边界问题通过 hard code 兜底，通过 channel 回复 | 需求 |  | P1 | 韩沅锡 | 待修复 |  |  |  |  | 韩沅锡 |  |  |
| 没办法通过问答获取所有的 model prvidoer 和模型，以及切换，需要支持一下 | 需求 | image.png | P0 | 席瑞 | 修复中 |  |  |  |  | 黄巍 |  |  |
| chat 飞书没有输入框 |  | img_v3_02vu_d4f368ee-cf3a-4a7d-b4d2-1ccc55b7e7eg.png | P0 |  | 不是问题 |  |  |  |  | 黄巍 |  |  |
| 更新版本后，第一次打开，提示not run |  |  | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 更新版本后，配置记录丢失，需要重新配置一遍飞书 |  |  | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 落地页多语言还没有展示 |  | image.png | P0 | 唐其远 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 下载的 dmg 名称还没换，这个 donwload 最好是去 github 的 release 界面，然后 download？，让所有人去我们 github 点 星星 |  | image.png | P0 | 唐其远 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 落地页文案内容有问题 |  | img_v3_02vu_5e2d2bc5-9e79-411b-a617-3006c1bd62dg.jpg | P0 | 唐其远 | 已上线 |  |  |  |  | 黄巍 |  | 落地页 |
| 模型配置目前改了不生效，而且我们应该支持非常方便的 ui 切换，以及通过自然语言切换 |  | image.png | P0 | 席瑞 | 已上线 |  |  |  |  | 黄巍 |  | 模型配置 |
| 落地页文案内容有问题 |  | img_v3_02vu_5e2d2bc5-9e79-411b-a617-3006c1bd62dg.jpg | P0 | 唐其远 | 已上线 |  |  |  |  | 黄巍 |  | 落地页 |
| 模型配置目前改了不生效，而且我们应该支持非常方便的 ui 切换，以及通过自然语言切换 |  | image.png | P0 | 席瑞 | 已上线 |  |  |  |  | 黄巍 |  | 模型配置 |
| 模型配置目前改了不生效，而且我们应该支持非常方便的 ui 切换，以及通过自然语言切换 | Bug |  | P0 | 席瑞 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 如果 bot 遇到错误，应该需要给一个程序化回复去群里或者文档进行求助 | 需求 | image.png | P1 | 韩沅锡 | 待修复 |  |  |  |  | 黄巍 |  |  |
| 会话还没有出现，聊天了半天都不出现 |  | image.png | P0 | 唐其远 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 支持添加硅基流动等模型模型自定义供应商 | 需求 |  | P0 | 席瑞 | 修复中 |  |  |  |  | 黄巍 |  |  |
| 技能安装了还是会显示未安装，比如 weather，貌似信息会重置 | Bug | image.png | P0 | 张弛 | 已修复可验收 |  |  |  |  | 黄巍 |  |  |
| 支持电脑端能够支持做 update |  |  | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 支持电脑端能进防止进入休眠模式 | 需求 |  | P1 | 唐其远 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 文档，github readme，相应的围绕最新的定位和文案刷一版本 |  |  | P0 | 孙庆雨 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 整个运营和产品视角的入口全链路体验，能够达到邀请第一位外部用户的状态 | Bug |  | P0 | 王丹,李林芯 | 待修复 |  |  |  |  | 黄巍 |  |  |
| check 最新的 logo 、文案、链接是不是最新的，确保 ready 状态， 包括网页的 title、落地页、产品内部页面的内容是不是一致可替换 | 需求 | image.png | P0 | 李锦威,孙庆雨 | 待修复 |  |  |  |  | 黄巍 |  |  |
| 这里的文件名可以改  simplest openclaw desktop 吗 |  | image.png | P0 | 孙庆雨,杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 技能相关的 ready，能够端到端可用 | 需求 |  | P0 | 张弛 | 待修复 |  |  |  |  | 黄巍 |  |  |
| 围绕技能和产品的端到端的演示案例和内容要提前准备好 | 需求 |  | P0 | 李锦威,蔡琪玲 | 待修复 |  |  |  |  | 黄巍 | 技能相关的 ready，能够端到端可用 |  |
| 版本升级判断有问题 |  | image.png,image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
|  去登录的整个登录页面左侧内容有问题，而且那个 star 是不是 |  | image.png | P0 | 杨瑾龙,范桢 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 多语言不统一，左下角的展示有歧义，到底现在是 en 还是 cn，以及左侧文字是中文，更新的显示是英文 | Bug | image.png | P0 | 杨瑾龙,唐其远,范桢 | 已修复可验收 |  |  |  |  | 黄巍 |  |  |
| 点击下载新版本有延迟，明显卡顿之后才反应，最好能有个丝滑的过渡动画 |  | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 对话显示的是d6526021-722e-40df-b2d9-4f0643cfc734，看不清楚是跟谁的对话 |  | image.png | P1 | 唐其远 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 显示 download 失败了 |  | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 全链路的语言应该保持一致性，比如我设置为中文的时候，打开文档应该默认也要切换到中文的状态文档 | Bug | image.png,image.png | P0 | 唐其远,孙庆雨 | 已修复可验收 |  |  |  |  | 黄巍 |  |  |
| 落地页还没有刷成最新的文案，以及需要 check 一下链接是否存在，包括最底部的招聘、社媒等渠道等 | 需求 | image.png | P0 | 唐其远,李锦威,王成龙 | 待修复 |  |  |  |  | 黄巍 |  |  |
| 客户端登录页面文案也要更新下 |  | image.png | P1 | 李锦威 | 不是问题 |  |  |  |  | 李锦威 |  |  |
| 从这里跳到这个页面有点奇怪吧，既不能点 star，一般人也看不懂怎么下载 |  | img_v3_02vv_07cc81e6-5ecb-4f67-ac04-f2bfc4f12e5g.jpg,img_v3_02vv_e8c67820-7b5b-4ba6-af66-587ef6b46ceg.jpg | P1 | 李锦威 | 已上线 |  |  |  |  | 李锦威 |  |  |
| doc 里面具体的权限列表是不是也要列一下？ | 需求 | image.png | P1 | 李锦威 | 待修复 |  |  |  |  | 李锦威 |  |  |
| 在配置 channel 之后，等待重启的过程中是不是应该提示大概需要多好秒？目前体验很长，以及可以优化吗，然后就是 loading 过程中不应该允许点击 chat 把，应该显示禁用 |  | image.png,image.png | P0 | 杨瑾龙,范桢 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 目前技能哪里导入好像还不可以使用 |  | image.png | P0 |  | 已上线 |  |  |  |  | 黄巍 |  |  |
| 技能是不是缺乏一些优化数据，以及排序展示，根据 clawhub 的一些 popuplar 的一些情况展示，现在貌似按照字母序排序，导致前面的都没啥用技能 | 需求 | image.png | P0 | 张弛,范桢 | 已修复可验收 |  |  |  |  | 黄巍 |  |  |
| 这个 installing 预计耗费多少时间，或者能类似给个动画吗，比如下载进度条，而且现在切到到新 tab 这个任务会被打断 | 需求 | image.png | P0 | 范桢,张弛 | 待修复 |  |  |  |  | 黄巍 |  |  |
| 而且安装完之后就会被滤掉，应该显示已经安装，不应该滤掉 | 需求 |  | P0 |  | 待修复 |  |  |  |  | 黄巍 | 这个 installing 预计耗费多少时间，或者能类似给个动画吗，比如下载进度条，而且现在切到到新 tab 这个任务会被打断 |  |
| 这个 icon 还是和左边栏没垂直对齐 |  | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 对话完之后还是没有展示消息，以及整个消息的 UI 有问题，然后消息的名称貌似取得不对，取成 UUID 了 |  | image.png | P0 | 唐其远,范桢 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 左侧没有使用有透明度的磨砂玻璃效果，然后感觉这个侧边栏的线太模糊了，应该需要有阴影，能看出边界，最好支持可以拖拽调整边框 |  | image.png | P0 | 范桢,杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 今日消息数量还是0，没实时统计 |  | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 切换了模型没有生效 |  | image.png,image.png | P0 | 席瑞,杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 模型 check 的按钮位置和 ux 没有还原设计稿 | 需求 | image.png | P0 | 范桢,席瑞 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 切换模型之后一直卡着，没有回消息 |  | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 席瑞 |  |  |
| 滚动条有些宽 | Bug | image.png | P2 | 范桢 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 默认语言根据首次用户输入返回 | Bug | image.png | P1 | 李锦威 | 待修复 |  |  |  |  | 李锦威 |  |  |
| Skill 首页 install Skill 还是会安装失败 | Bug | 录屏2026-03-20 10.42.41.mov | P0 | 张弛 | 已修复可验收 |  |  |  |  | 尚欣雨 |  |  |
| 导入按钮点了没反应 |  | image.png | P0 | 张弛 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 技能页切换 tab，切换到推荐，3 个 tab 数量都变成 0 了 | Bug | 录屏2026-03-20 10.47.43.mov | P0 | 张弛 | 验收未通过 |  |  |  |  | 尚欣雨 |  |  |
| Custom 选择了模型，设置页没有展示选择状态 | Bug | image.png,image.png | P1 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 配置 slack 失败，中断服务后一直提示‘正在配置技能’，已经安装的技能找不到了 | Bug | 录屏2026-03-20 11.17.30.mov,image.png | P0 | 张弛 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| 已安装技能，点击关闭按钮，直接移除技能了 | Bug | 录屏2026-03-20 11.26.23.mov,录屏2026-03-20 11.24.15.mov | P0 | 张弛 | 验收未通过 |  |  |  |  | 尚欣雨 |  |  |
| 线上的版本不应该支持 cmd+r 做刷新，也不能打开开发者工具 | 需求 | image.png | P0 |  | 已修复可验收 |  |  |  |  | 黄巍 |  |  |
| 未配置模型，对话读取的是最后一次对话配置的模型 |  | image.png,image.png | P0 |  | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 更新失败 Update failed: Cannot find channel "latest-mac.yml" update info: HttpError: 404 "method: GET url: https://desktop-releases.nexu.io/stable/latest-mac.yml?noCache=1jk4kuqsi\n\nPlease double check that your authentication token is correct. Due to security reasons, actual status maybe not reported, but 404.\n" Headers: { "cf-cache-status": "DYNAMIC", "cf-ray": "9df1a9eb09e62d85-IAD", "content-encoding": "zstd", "content-type": "text/html", "date": "Fri, 20 Mar 2026 03:34:53 GMT", "nel": "{\"report_to\":\"cf-nel\",\"success_fraction\":0.0,\"max_age\":604800}", "report-to": "{\"group\":\"cf-nel\",\"max_age\":604800,\"endpoints\":[{\"url\":\"https://a.nel.cloudflare.com/report/v4?s=YtPAZ%2F0%2Fad3eH3i1SMb1O1%2FXs58WTNG4LmRQfC8Zi%2BFScarwO7BCz7cckG8%2B%2B3HhDatib5KYWRgphl%2F3%2F7FQ1Jc3b6gk%2FG%2BSr7JNq%2BTuLWnw6QPkNjx1jA%3D%3D\"}]}", "server": "cloudflare" } at l (file:///Users/mrc/Projects/nexu-io/nexu/apps/desktop/release/mac-arm64/Nexu.app/Contents/Resources/app.asar/dist-electron/main/index-wSEcHwHy.js:20115:12) at r.handleResponse (file:///Users/mrc/Projects/nexu-io/nexu/apps/desktop/release/mac-arm64/Nexu.app/Contents/Resources/app.asar/dist-electron/main/index-wSEcHwHy.js:20194:11) at ClientRequest.<anonymous> (file:///Users/mrc/Projects/nexu-io/nexu/apps/desktop/release/mac-arm64/Nexu.app/Contents/Resources/app.asar/dist-electron/main/index-wSEcHwHy.js:20172:18) at ClientRequest.emit (node:events:519:28) at SimpleURLLoaderWrapper.<anonymous> (node:electron/js2c/browser_init:2:123892) at SimpleURLLoaderWrapper.emit (node:events:519:28) | Bug | image.png | P0 |  | 已修复可验收 |  |  |  |  | 陈哲 |  |  |
| 对话 channel 展示的 web，icon 也是，不知道是哪个渠道的对话 |  | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 然后就是如果我 disconnect channels 之后，再链接，同一个 channels 会复用数据吗，感觉应该要复用的 |  |  | P0 | 杨瑾龙 | 不是问题 |  |  |  |  | 黄巍 |  |  |
| 现在还是时回复时不回复的，问题还是挺大的 | Bug |  | P0 | 杨瑾龙 | 待修复 |  |  |  |  | 黄巍 |  |  |
| agent 准备就绪弹窗看起来有 2 个 | Bug | img_v3_02vv_eaa9d441-f488-4c1d-b1dd-002f619a5d3g.jpg,image.png | P1 | 范桢,杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 拖拽skill的时候，经常会打开两个 | Bug | iShot_2026-03-20_12.01.13.mp4 | P0 | 张弛 | 待修复 |  |  |  |  | 孙庆雨 |  |  |
| 切换模型，Agent 会启动 2 次 |  | nexu-logs-AmyMacBook-Pro-2026-03-20.tar.gz,录屏2026-03-20 14.21.19.mov | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 连接新的 Channel 之前已经连接的 channel 会展示已断开 |  | 录屏2026-03-20 14.37.08.mov,nexu-logs-AmyMacBook-Pro-2026-03-20.tar.gz | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 会话响应速度慢了很多，每次对话都要1 分钟以上才有回复/Claude | Bug | nexu-logs-AmyMacBook-Pro-2026-03-20.tar.gz,image.png | P0 | 杨瑾龙 | 已修复可验收 |  |  |  |  | 尚欣雨 |  |  |
| HTTP 400: HTTP error from vertex: 400/（gemini-3.1-flash/pro、Gemini3 flash） | Bug | image.png | P0 | 刘毅,陈哲 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 按照教程配置好 bot了之后私聊有反应但是群聊中没有反应 | Bug | image.png | P0 | 李锦威 | 已修复可验收 |  |  |  |  | 李锦威 |  |  |
| 在用户已登录的情况下，跳转至【web端教程页面】的语言与客户端语言没有保持一致性。客户端设置的是中文，web端显示是英文，用户体验突兀。 | Bug | image.png | P0 | 杨瑾龙 | 已修复可验收 |  |  |  |  | 蔡琪玲 |  |  |
| 产品用于已经设置为中文但是技能页面还是英文，没有保持语言一致性。 |  | image.png | P0 |  | 暂不修复 |  |  |  |  | 蔡琪玲 |  |  |
| 完成飞书连接后，当用户在电脑中同时存在：已登录【飞书客户端】和未登录的【Lark客户端】时点击【Chat in飞书】按钮后 ，会跳出【Lark】客户端登录页面，而不是跳转已登录【飞书客户端】 | Bug | 录屏2026-03-20 16.16.56.mov | P0 | 唐其远 | 待修复 |  |  |  |  | 蔡琪玲 |  |  |
| 在各渠道教程文档【常见问题】下方可以添加相对应的【社群入口按钮】or 【社群二维码】。 比如：【飞书群】更多使用Nexu 的经验、趣事、疑问，欢迎进群一起交流。 | 需求 | image.png | P0 | 孙庆雨 | 待修复 |  |  |  |  | 蔡琪玲 |  |  |
| Nexu 0.1.3nightly2 最新版本，在飞书对话框里每次提问都重复回答2遍 | Bug | nexu-logs-caiqilingdeMacBook-Air-2-2026-03-20.tar.gz,image.png | P0 | 韩沅锡 | 已修复可验收 |  |  |  |  | 蔡琪玲 |  |  |
| 私聊卡了不回消息了，群聊还可以正常回复（私聊上下文过长，LLM Request time out) | Bug | nexu-logs-AmyMacBook-Pro-2026-03-23.tar.gz,image.png,nexu-logs-AmyMacBook-Pro-2026-03-20.tar.gz,image.png | P0 | 杨瑾龙 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| 飞书上称呼 discord 的称呼，串台了 |  | image.png | P0 |  | 不是问题 |  |  |  |  | 蔡琪玲 |  |  |
| agent 处理中的时候应该展示 loading 中 |  | image.png | P0 |  | 已上线 |  |  |  |  | 黄巍 |  |  |
| 最新版本无法在桌面端内部登陆 |  | 截屏2026-03-20 16.47.14.png | P0 |  | 已上线 |  |  |  |  | 李林芯 |  |  |
| 对话内容，机器人回复的空白对话框，回复的内容与实际没对上，还有一些多余的信息 |  | image.png,nexu-logs-AmyMacBook-Pro-2026-03-20.tar.gz,image.png | P0 | 唐其远 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 这里消息有问题 |  | image.png | P0 | 唐其远 | 已上线 |  |  |  |  | 尚欣雨 |  |  |
| 线上隐私协议和用户条款的样式问题 | 需求 |  | P2 | 杨瑾龙 | 待修复 |  |  |  |  | 孙庆雨 |  |  |
| 对话名称私聊取名称、群聊取群名称吧 | Bug | image.png,img_v3_02vv_9c1148a0-e0b0-4ed6-b050-03ca193f037g.jpg | P0 | 唐其远 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| 消息 UI 的还原问题，包括需要打开 UI 会话 |  | img_v3_02vv_cb65dbcc-1c15-41a8-a37f-4d5a68ade78g.jpg | P0 | 唐其远 | 已上线 |  |  |  |  | 黄巍 | 这里消息有问题 |  |
| 偶发消息重复发送，对话里没有同步重复的消息内容 | Bug | nexu-logs-AmyMacBook-Pro-2026-03-20.tar.gz,image.png,image.png | P1 |  | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| 已登录的情况下，访问nexu.io会被跳转到https://nexu.io/auth | Bug | Screenshot 2026-03-20 at 18.00.24.png | P1 | 唐其远 | 已上线 |  |  |  |  | 孙庆雨 |  |  |
| 上下文很长，会话速度越来越慢，/reset 后所有的会话记录都清空了，长期看会话记录会越来越多，总会到达极限，是不是做一下处理，让用户选择性保留哪部分记忆，去除不必要的记忆 | Bug | img_v3_02vv_51bc8afa-9401-47ea-b115-3ce5ef0fbd3g.jpg,img_v3_02vv_dbd51779-c3e8-488a-86b1-7c8a500789eg.jpg | P0 | 孙庆雨 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| 切换有一些时间，需要提示用户 |  | image.png | P0 | 杨瑾龙 | 已上线 |  |  |  |  | 黄巍 |  |  |
| 界面展示优化 | 需求 | image.png | P2 | 唐其远 | 修复中 |  |  |  |  | 尚欣雨 |  |  |
| Skill 导入不知道能导什么类型的文件，.skill 文档无法导入 | Bug | image.png | P0 | 范桢,张弛 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| Custom 配置 key 切换本地模型后机器人读不到模型 | Bug | image.png | P0 | 杨瑾龙 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| 飞书对话消息同步，还是会有多余消息展示出来 | Bug | image.png,nexu-logs-AmyMacBook-Pro-2026-03-23.tar.gz,image.png | P0 | 唐其远 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| slack 渠道配置后一直在 Restarting，取消连接还一直在 Configuring skills | Bug | image.png,image.png,image.png | P0 | 杨瑾龙 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| Settings 页面点击Workspace 提示找不到该文件 | Bug | image.png,image.png | P0 | 唐其远,孙庆雨 | 修复中 |  |  |  |  | 尚欣雨 |  |  |
| 隐私政策、服务条款打开 Nexu icon 是裂的 https://nexu.io/terms/ https://nexu.io/privacy/ | Bug | image.png,image.png,image.png | P0 | 孙庆雨 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| Nexu 退出再打开提示应用不能再打开（直接从后台退出稳定复现） | Bug | 13851e5466b8f6f033ea0d0d252652f9.png | P0 | 韩沅锡 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| 客户端skill安装不成功 | Bug | 截屏2026-03-23 15.33.07.png | P0 |  | 待修复 |  |  |  |  | 李林芯 |  |  |
| 微信没有跳转入口，要不先隐藏了 | Bug | image.png,image.png | P1 | 孙庆雨 | 验收通过，待上线 |  |  |  |  | 尚欣雨 |  |  |
| 没有登录 Nexu，没配置 API Key，对话提示的是英文 | Bug | image.png | P1 | 孙庆雨 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| nexu对话语言不统一 （韩文+中文+英文夹杂） | Bug | 截屏2026-03-23 16.11.43.png | P1 |  | 待修复 |  |  |  |  | 李林芯 |  |  |
| nexu对话断层 | Bug | 截屏2026-03-23 16.53.31.png | P0 |  | 待修复 |  |  |  |  | 李林芯 |  |  |
| 读取飞书文档报错 | Bug | nexu-logs-AmyMacBook-Pro-2026-03-23.tar.gz,image.png | P0 | 杨瑾龙 | 待修复 |  |  |  |  | 尚欣雨 |  |  |
| 使用/new 命令以后，对话不能获取到群名称、渠道了 | Bug | image.png | P0 | 唐其远 | 待修复 |  |  |  |  | 尚欣雨 |  |  |

## Provenance

Formalized by Open Design from candidate c9cfced3-64d1-4ff4-b0f9-4a23cd2fadfc.
