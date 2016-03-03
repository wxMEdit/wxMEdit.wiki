<!-- vim: set ambw=double: -->
<!-- order by Language Name in English -->
**简体中文 [正體中文](Home_zh_TW) [English](/hltj/wxMEdit/wiki) [Deutsch](Home_de_DE) [日本語](Home_ja_JP) [Polski](Home_pl_PL) [Русский](Home_ru_RU) [Español](Home_es)**
## wxMEdit
  * wxMEdit 是一个用 C++、wxWidgets 实现的跨平台的文本/十六进制编辑器。
  * wxMEdit 是已停止开发的 [MadEdit](http://sourceforge.net/projects/madedit/) 的改进版。
  * wxMEdit 可进行文本编辑/列编辑/十六进制编辑。另外支持实用功能如：如书签、语法高亮、编码识别和转换、自动换行、字数统计及自动更新等。
  * wxMEdit 不仅在文本/列模式下支持各常用编码（UTF-8/16/32、ISO-8859-x、CP125x、KOI8、GB18030、Big5……），在十六进制模式下也支持。
  * 本项目旨在提供一个持续维护、有 bug 修复、功能改善及重构的文本/十六进制编辑器。

## 相对 MadEdit 0.2.9 主要改动
  * 新增**杀手级功能**:
     * GB18030 的 BOM 支持。
     * 插入有序序列。
     * 中文、日文、泰文、高棉文以及缅甸文等断词。
     * 自动换行符合 Unicode® 标准附件 `#14`: Unicode 换行算法。
  * 新增自动更新检测功能。
  * 新增书签功能。
  * 新增标签右键菜单。
  * 新增历史纪录清除功能。
  * 新增三击选择一行功能。
  * 新增 FreeBASIC 语法支持。
  * 新增将 Windows 下配置文件放在 %APPDATA% 目录中的选项。
  * 改进查找/替换支持。
  * 改进 Mac OS X 支持。
  * 改进 Windows 系统集成。
  * 改善编码识别效果。
  * 改进十六进制编辑支持。
    * 十六进制区域复制/粘贴数据格式新增更多选择。
    * 新功能：在十六进制区域覆盖粘贴。
  * 改进编码支持。
    * 新增编码分组功能。
    * 新增编码：ISO-8859-16、Windows-1258、KOI8-R、KOI8-U、GB18030、CP850、CP852、CP855、CP866、用于 ASCII 艺术的 CP437 变体。
  * 用 Code::Blocks wxSmith 重新设计对话框。
  * 更新翻译。
    * 新增西班牙文翻译。
    * 新增俄文翻译。
    * 新增德文翻译。
    * 新增波兰文翻译。
    * 更新简体中文、繁体中文及日文翻译。
  * 修正一些崩溃及其他问题。
  * 改进构建及打包配置。

更多改动参见 [改动记录](/hltj/wxMEdit/blob/master/ChangeLog)。

## 功能特性
  * wxMEdit 支持 MS-Windows、Linux、FreeBSD、Mac OS X 平台。
  * 自动检测更新。
  * 支持书签功能。
  * 文本编辑、列编辑、十六进制编辑。
  * 十六进制模式下，wxMEdit 可以打开最大 32GB（INT_MAX*16）的大文件。
  * 可以像浏览器一样运行时改变编码。
  * 支持多种编码如：
    * Unicode（UTF-8、大/小端次序的 UTF-16/32）；
    * ISO-8859-1～16、Windows-1250～1258；
    * KOI8-R/U；
    * MS936(GBK\*)、GB18030、MS950(Big5\*)、Windows-31J(Shift-JIS\*)；
    * 等等。
  * 支持 non-BMP Unicode 字符，如 Ext-B/C/D/E 汉字、苗文、数学用字母、音乐符号、Emoji 等。
  * 如果当前编码不支持输入的字符，该字符会转为 Unicode 转义格式（目前只支持 Unicode 码值格式）。
  * 正则表达式查找/替换。
  * 单个实例打开多个文件。
  * 多种语言的语法高亮，如：
    * awk、C/C++、CSS、diff/patch、D、DOS 批处理、Flash ActionScript、HTML、Java、JavaScript、JSP、Lua、Pascal、PHP、Perl、Python、Ruby、UNIX Shell 脚本、x86 汇编、XML、Fortran、TeX/LaTeX、Squirrel、C#、Visual Basic、ASP(VBScript)、SQL、Verilog、HDL、FreeBASIC。
  * wxMEdit 可以查看 ASCII-Art 文件如果有合适的等宽字体如：
    * Windows/Mac OS X 的 Courier New；
    * Mac OS X 的 Andale Mono、Courier、Menlo、Monaco；
    * 类 Unix 系统的 Console 和 Fixed；
    * DejaVu Sans Mono、Free Mono、Liberation Mono 等等。
