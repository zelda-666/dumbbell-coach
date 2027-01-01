# 哑铃动作教练 · Dumbbell Coach

**用手机检查健身动作，看看哪一次扣了分、扣在哪里、下次怎么改。**

打开网页，选好动作，用摄像头实时训练，或导入已经拍好的视频。哑铃动作教练会自动计次，把每次动作的幅度、轨迹和节奏与参考示范对比，给出百分制评分和纠正建议。无需注册，姿态识别在浏览器本地运行，训练视频不会上传。

[![打开训练台](open-coach.svg)](https://zelda-666.github.io/dumbbell-coach/)　[体验哑铃弯举评分](https://zelda-666.github.io/dumbbell-coach/?motion=0&help=tempo)　[看原地箭步蹲纠错图](https://zelda-666.github.io/dumbbell-coach/?motion=13&help=fix)

第一次用可以先点「体验哑铃弯举评分」，不用开摄像头。点开单次评分，看看下放太快会扣多少分，再对照示范看用时差在哪里。

## 20 个训练动作与 40 组纠错图

每个动作都有手机摆放示意、视频教程和两组正误对照图。点击动作名即可查看纠错图。

| 训练部位 | 动作与纠错图 |
| --- | --- |
| 胸部 | [哑铃卧推](https://zelda-666.github.io/dumbbell-coach/?motion=1&help=fix)、[俯卧撑](https://zelda-666.github.io/dumbbell-coach/?motion=4&help=fix)、[上斜哑铃卧推](https://zelda-666.github.io/dumbbell-coach/?motion=6&help=fix)、[哑铃飞鸟](https://zelda-666.github.io/dumbbell-coach/?motion=7&help=fix) |
| 背部 | [单臂哑铃划船](https://zelda-666.github.io/dumbbell-coach/?motion=2&help=fix)、[俯身双臂哑铃划船](https://zelda-666.github.io/dumbbell-coach/?motion=10&help=fix)、[引体向上](https://zelda-666.github.io/dumbbell-coach/?motion=11&help=fix) |
| 腿部 | [高脚杯深蹲](https://zelda-666.github.io/dumbbell-coach/?motion=3&help=fix)、[行走箭步蹲](https://zelda-666.github.io/dumbbell-coach/?motion=12&help=fix)、[原地箭步蹲](https://zelda-666.github.io/dumbbell-coach/?motion=13&help=fix)、[哑铃罗马尼亚硬拉](https://zelda-666.github.io/dumbbell-coach/?motion=14&help=fix)、[保加利亚分腿蹲](https://zelda-666.github.io/dumbbell-coach/?motion=15&help=fix)、[前跨箭步蹲](https://zelda-666.github.io/dumbbell-coach/?motion=19&help=fix) |
| 肱二头肌 | [哑铃弯举](https://zelda-666.github.io/dumbbell-coach/?motion=0&help=fix)、[锤式弯举](https://zelda-666.github.io/dumbbell-coach/?motion=16&help=fix)、[坐姿集中弯举](https://zelda-666.github.io/dumbbell-coach/?motion=17&help=fix)、[坐姿哑铃弯举](https://zelda-666.github.io/dumbbell-coach/?motion=18&help=fix) |
| 肱三头肌 | [颈后哑铃臂屈伸](https://zelda-666.github.io/dumbbell-coach/?motion=5&help=fix)、[俯身哑铃臂屈伸](https://zelda-666.github.io/dumbbell-coach/?motion=8&help=fix)、[凳上臂屈伸](https://zelda-666.github.io/dumbbell-coach/?motion=9&help=fix) |

想看进步时，打开「训练记录」，按动作和重量筛选，再点趋势图上的某一组，就能逐次查看扣分原因。评分受机位和遮挡影响，适合在相同条件下比较自己的训练表现。

**Dumbbell Coach** is a browser-based workout form checker powered by MediaPipe Pose. Use a camera or a recorded video for automatic rep counting, exercise form analysis and per-rep feedback. Track progress across 20 strength exercises. Training videos stay on your device.

## 本地运行

[下载含完整源码和素材的工程](./dumbbell-coach.zip)，解压后执行 npm ci 和 npm run build。下文路径均以解压后的工程为准。

在 Mac 上双击「打开训练台.command」，用浏览器打开 http://localhost:5198/ 。如果已启动，可以直接打开地址。关闭提供服务的终端窗口会停止访问。打包版已包含模型、运行库、插图与示范，无需联网下载模型。需安装 Python 3。

## 训练隐私

首次使用摄像头时，先阅读说明，点「继续开启摄像头」才会请求访问。选择「暂不开启」不会启动相机。可在「偏好设置 → 查看训练隐私说明」重新查看。

在训练台或偏好设置里打开「无痕训练」，摄像头和导入的训练视频都只用于本组复盘。离开复盘后，应用不会把这组录像、轨迹或成绩写入训练历史。不会删除原视频或清空已有记录。关闭无痕后恢复原来的训练设置和录像保存偏好。浏览器会记住无痕开关和已确认隐私说明的状态。已有记录仍可查看，共用设备时可在训练记录中逐组删除。

无痕训练不清除浏览器访问历史。[GitHub Pages](https://docs.github.com/zh/pages/getting-started-with-github-pages/what-is-github-pages) 会出于安全目的记录访问 IP。

## 教程与评分

选「机位与教程 → 纠错图」，或从「动作示范」进入。每个动作有两组红绿对照，圆圈标出重点，箭头表示移动方向。[原地箭步蹲纠错图](https://zelda-666.github.io/dumbbell-coach/?motion=13&help=fix) 可直接打开。图是教学示意，不能据此断定每个自查项都被检测到。

实时训练与历史复盘根据扣分项展示本次与参考的角度、腕距、相对轨迹或阶段用时。路径图中的圆圈表示偏差较大的时刻，辅助关节对照显示选中时刻的读数。评分计算沿用原有规则。

每个动作提供准备姿势、分步动作、幅度和呼吸提示、两项常见问题及改法。20 项的「动作示范」和「动作教程」均提供 [B 站官方播放器](https://player.bilibili.com/)。点「在本页播放 B 站视频」才会连接哔哩哔哩，支持全屏。第三方会收到网络请求、IP 等常规访问数据，播放器不获相机和麦克风权限。应用不会将训练视频或成绩发送给它。原站访问限制、网络和浏览器设置可能影响播放。

箭步蹲的站位和步法可对照 [原地分腿蹲](https://coreboundfit.com/technique/split-squat/)、[前跨收回](https://www.strengthlog.com/dumbbell-lunge/) 和 [行走箭步蹲](https://www.strengthlog.com/dumbbell-walking-lunge/)。其他要点参考 [Mayo Clinic 力量训练](https://www.mayoclinic.org/healthy-lifestyle/fitness/in-depth/weight-training/art-20045842?p=1)、[ACE 上斜推举](https://www.acefitness.org/resources/everyone/exercise-library/25/incline-chest-press/) 等。

- 从「机位与教程」查看手机的俯视摆放图、镜头高度、取景范围和常见错误。短片支持点按起始、转折和返回三处定位。开摄像头后先检查关键关节，连续入镜约 3 秒后自动记录，亦可手动开始。取景检查不测量实际距离和固定架是否稳固。
- 想看具体纠错，可以打开「哑铃弯举 → 动作示范 → 体验纠错示例」。这个教学片段加速了下放阶段，供试用，不计入个人记录。
- 动作分满分 100 分。动作幅度 40 分，分别看起始、转折和结束时的主关节读数。过程轨迹 40 分，比较去除时长与整体幅度影响后的曲线，以及可见的辅助关节和躯干角度。节奏 20 分，分别比较两个阶段用时。不同目标节奏可通过自选参考调整。分值是本应用的启发式估计，不能作为安全结论。
- 本组均分仅统计可评分的完整次数。未校准、轨迹不足或机位明显不匹配时不打分。自选参考只用于对应动作。进入「训练记录」按动作或重量筛选，趋势展示最近 12 组同一参考的有效评分。上次、最高分和进步提示以相同筛选为准。更换参考后，原有记录仍可在列表查看。
- 点选趋势图的圆点或逐组记录，打开某组后选第几次查看扣分、对应阶段和下一次改法。旧记录按保存的参考和轨迹即时计算分数。沿用同一内置短片的旧记录会使用该短片重新校准后的参考，原始记录不变。保存了录像时可定位回看，未保留录像的历史没有视频画面。
- 练习要点参考 [Mayo Clinic 弯举](https://www.mayoclinic.org/healthy-lifestyle/fitness/multimedia/biceps-curl/vid-20084675)、[ACE 三头训练](https://www.acefitness.org/certifiednewsarticle/1562/ace-sponsored-research-best-triceps-exercises/) 和 [StrengthLog 动作库](https://www.strengthlog.com/exercise-directory/)。距离、高度和评分阈值属于本应用的拍摄与比较建议。

## 第一次使用

1. 进入「哑铃弯举 → 动作示范 → 用示范体验复盘」，可用一段现成的真人弯举跑完整个分析流程。体验结果不写入历史。
2. 在「动作库」选动作，按示范机位拍摄。设置重量和次数，选择摄像头或导入本机视频。尽量使用单人、固定机位、没有剪辑的片段，包含完整的起始、转折和返回。
3. 在复盘中点选次数，查看关节轨迹、节奏、角度变化、组内相对速度和偏差。支持单次慢放。摄像头模式的语音提示在完成一次动作后播报，需浏览器提供中文语音。
4. 更换参考时，从「动作示范 → 导入参考视频」选择你有权使用的同动作教学片段，回看后选中一次完整动作并点「用作参考」。可在同一入口恢复默认值。

## 手机访问

双击「手机局域网.command」，用同一可信 Wi-Fi 下的手机打开终端显示的地址。该模式只共享 dist 内的静态网页，局域网设备可以访问这些文件。手机可以从相册导入视频。浏览器调用摄像头需要安全上下文，在手机上实时拍摄请将 dist 目录部署到受信任的 HTTPS 站点。线上与本机网址的历史记录各自独立。参见 [MDN 摄像头权限说明](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)。

## 数据与限制

- 默认只持久化分析结果。在设置中开启录像保存后，新训练结果和录像会写入当前浏览器的 IndexedDB。自选参考只保留轨迹。清理站点数据将同时清除历史。手机与电脑不会同步。
- 20 个动作均有评分参考。10 个包含 wger 的开放授权短片，可离线播放。8 个使用 StrengthLog 教学动图的测量数据。[哑铃飞鸟](https://www.bilibili.com/video/BV18S4y1C7MY/?t=42) 和 [坐姿哑铃弯举](https://www.bilibili.com/video/BV1m64y1t74Z/?t=2) 使用对应 B 站教程画面的手动关键点标注，仅比较主指标、轨迹和用时。未复制或托管 B 站视频。详见 [来源与许可](credits.txt)。
- [原地箭步蹲](https://zelda-666.github.io/dumbbell-coach/?motion=13&help=form) 在下蹲和起身期间保持前后站位，站稳再换腿。[前跨箭步蹲](https://zelda-666.github.io/dumbbell-coach/?motion=19&help=form) 迈出的脚收回起点。[行走箭步蹲](https://zelda-666.github.io/dumbbell-coach/?motion=12&help=form) 后腿向前迈，连续前进。交替练习请选自动追踪，每侧蹲起计一次。三种动作各自保存历史，评分不判断步法类别。画面清晰时才依据两脚投影的倾斜度提示复查后脚跟，不扣分。
- 提拉和“蒙古深蹲”暂对应哑铃罗马尼亚硬拉和保加利亚分腿蹲，请先核对动作。
- 每个内置参考取一次示范。除手动标注的两项，其余用 MediaPipe Pose Landmarker Lite 提取关节点（前跨和行走箭步蹲采用单机位三维估计，其余采用二维投影），按转折点分两段，重采样为 21 点。视频导入每秒采样 12 次。速度由主要关节的幅度和用时估算，最快一次为 100%。飞鸟使用腕间距与肩宽比，遮挡、手腕跳动或肩宽估计异常会中断计次。标注时间与测量依据见 bili-references.mjs，执行 node bili-references.mjs --write 可重新生成这两项参考。旧的仅计数记录沿用原状态。
- 屏幕投影、遮挡、左右侧混淆和体型差异都会影响判断。相似度是启发式比较，没有经过专业准确率验证，不能直接说明姿势安全或发力正确。页面不识别哑铃重量，也不测量米每秒。
- 封面与动作插图为示意图，不参与轨迹计算。

## 开发与验证

本分支根目录为直接发布的静态站点。源码包内可执行 npm run pages 测试并生成标准 docs 目录。

使用 Node.js 和 npm。在项目目录执行 npm ci 和 npm run build。npm test 运行逻辑测试。启动本地训练台后，npm run smoke 验证参考导入、复盘与历史，npm run verify 逐条测试内置短片。这两项需要 Microsoft Edge，测试使用隔离的浏览器上下文。calibration.mjs 和 templates.mjs 是离线提取工具，输入目录需包含编号对应的 12 fps 示范视频和来源清单，应用运行无需这些原始文件。

内置短片以实际发布的片段校准。将短片按 v编号.mp4 命名，运行 calibration.mjs 提取关节点，再用 node align-references.mjs 关节点目录 --write 更新参考。检测阈值来自完整视频，评分轨迹来自对应短片。

行走与前跨使用独立的本地源文件 v12.mp4 和 v13.mp4（这里的 v13 指前跨素材，与内置原地示范分目录）。将相同的两个片段放在两个空目录，分别执行 node calibration.mjs 像素目录 和 node calibration.mjs 空间目录 --world，然后执行 node lunge-references.mjs 像素目录 空间目录 --write。外部教学动图未随工程分发。
