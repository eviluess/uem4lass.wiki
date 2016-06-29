安装说明：

1、需要额外的LASS Legato Sordino音色库 (如果是从Eviluess的网盘下载完整版，就已经自带了)
2、本音色库与Sordino音色库需放在同一个目录（用KontaktLibraryRegister工具可分开存放）
3、Sordino音色库必须命名为LASS Legato Sordino
4、解压setup后运行里头的setup来复制内容到Kotankt路径（否则无控件图），苹果同学根据之前经验自己复制文件

使用说明：

ARC模式使用通道：16

KSW：
所属音域：在乐器主音域最低的八度下1个八度
相对键位功能说明：
C: 全功能调节模式
#C: Trill
D: Spiccato
#D：Harmonic （仅限提供该采样的乐器）
E: Staccato
F：Pizzicato
#F：Bartock Bass Pizzicato（仅限提供该采样的乐器）

当切换到Stac, Harmonic或Bartok奏法时，力度大于99则激活Double模式
当切换到Trill奏法时，力度大于99则激活全音模式，否则激活的是半音模式

控制器一览(原厂控制器有*号标记)：

CC7*：主音量
CC10*：声相。当要使用CC20~CC29来做深度空间摆位时，推荐CC10=64（居中）

CC1: 仅调节长音符的采样动态层（ppp ~ fff）

CC11：仅调节“情感”
CC12：调节Spic和长音的混合度
CC13：调节Stac和长音的混合度
CC14：调节长音的分量

CC70：交叉Sustain和Sordino的强度 （0-->127 = Sustain -->Sordino）
CC70：交叉第一和第二独奏乐器 （0-->127 = 第一--> 第二），因为独奏版无Sordino奏法
CC77：交叉Sustain和Tremolo的强度 （0-->127 = Sustain -->Tremolo）

CC44：调节Spic的Slam
CC45：调节Stac的Slam
CC46：调节Pizz的Slam
CC47：调节Bartock Pizzicato的Slam

* 可分别通过CC44/CC12和CC45/CC13调节长音的音头
* 如果仅仅需要Spic和Stac混合，可以把CC14设置为0
* 或者使用KSW（根据场景需要选择最合理的方式）

CC43： 调节短音的最大强度

CC68：在KSW为C的时候，通过本控制器可开启Spic和Stac的RHYTHM效果。（0-63：Off， 64~127：On）

CC2*: Non-Vib ~ Vib （仅限于已经支持该采样的乐器）
CC4：打开或关闭EQ效果 （0~63:Off, 64~127:On）

CC9：控制Bartok的EQ过渡（0-->127 = 无EQ --> 有EQ）
CC9：Cello Full Staccato 的Slam版和Loose版选择 （0-63：Slam， 64~127：Loose）
 
CC110*：控制AMG
CC111*：选择Legato的模式

CC31: 经济模式开关，（0~63：关，64~127：开）
当启用经济模式后，可以解决某些低端机使用会CPU爆红的问题。
适合编曲模式（非实时演奏模式）。
在编曲的时候，若要预计使用Sustain/Tremolo/Sordino的过渡，则在对应的音符开始时把对应的控制器设置为1或者126。
而0和127用以停用X-fade。

也就是说在经济模式启用状态下，要过渡Sustain/Tremolo的情况，需要先写入CC77为1，然后再写音符，
这样才能在音符中途通过CC77渐变到127来产生Sustain-->Tremolo的效果。
如果音符出现前，CC77为0，则不能渐变。

CC20~29是ARC面板的控制器

CC20：左右
CC21：远近
CC22：宽窄
CC23：方向
CC24：干湿
CC25：色彩深度
CC26：混响
CC27：舞台开关
CC28：色彩开关
CC29：FX开关

*ARC面板的用法请参考自带说明书

CC3*：用来做实时Tuning ，可以做出极端效果

CC64*：强制Legato，或者节律的开关
CC83*：控制滑音的速度和断音的释放时间

CC90*：关闭Tuning表的脚本

CC121：复位，除了Pattern以外。包括复位Pattern序号。

Trill奏法：
激活奏法并使用Whole Trill：用99以上的力度通过#C
激活奏法并使用Half Trill：用99以下的力度通过#C
切换调：通过主音域最低音的下一个八度切换

Rhythm Pattern选择：
在KSW下一个八度的C~B来切换

为统一习惯，各个技法对应的通道也是固定的：

1     Sustain
2     Tremolo
3     Pizzicato
4     Spiccato
5     Staccato
6     Sordino / 2nd Chair
7     Harmonics
8     Trills
9     Bartock Bass Pizzicato


MIDI Learn：
在置顶的LASS2 Enhancer by Evi处可追加learn该面板的控制器。
比如追加用CC18控制Spic混合度（本来CC12的那个），那么CC18和CC12的效果等同。
因为新版升级后，有些旧版的控制器换了，如本来是CC40~43控制Slam的，现在因为强迫症换成了CC44~47（是CC12~15的LSB）。
如果之前做了曲子用到这些CC，可以learn回来
不过learn主要还是给MIDI键盘用的

在MIDI Learn激活期间经济模式按钮（Economy）转化为恢复控制器（Restore CCs）的按钮，点击之可去掉所有重新制定的控制器

禁止重新学习的控制器：CC15、16、19、30、112，以及此处列出的所有CC，避免冲突，有些是LASS内部中转用的CC


初始化工具：
通过点击第一或第二个音色的CCs Init Tool by Eviluess，可以进入初始控制器面板。
点击Drag to the host to init most main controls后放到宿主MIDI轨中完成操作
需要恢复更多控制器，就点击More CCS
要恢复所有控制器，就点击All CCs

修复的前作问题：
部分UI上的拼写错误
Violins I&II超高音的问题

修复的LASS2自带问题：
Bass 1/2 Chair 八度glissandi无声
所有短音的音高都重新一一校准了
大部分长音的音高和开头空白过长等问题也重新一一校准了

有任何疑问，联系
QQ： 1378820676
E-Mail: eviluess@qq.com

视频演示：http://v.qq.com/page/i/d/y/i03095lm1dy.html
