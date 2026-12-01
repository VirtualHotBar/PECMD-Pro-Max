# 把 GUI 脚本改成无界面 CLI（流水线/打包自动化）

适用：现有 PECMD 程序是窗口型工具，核心构建逻辑挂在控件和窗口子函数上，但流水线需要
`builder.exe --config x.ini --src ... --out ...` 这样无人值守地跑。

原则：**不要重写核心逻辑**。保留原窗口和控件，只加一层“隐藏窗口 + 工作线程 + 参数映射
+ 文件日志 + 进程退出码”。本页的写法在 PECMD 1.88.05.94 上实测通过。

## 1. 总体骨架

```wcs
#code=65001
ENVI^ EnviMode=1
ENVI^ ForceLocal=1
SET$ &NL=0d 0a

ENVI &::CLI=0
ENVI &::CLIEXIT=0
CALL CLI_PARSE %*
IFEX $%&::CLIHELP%=1, TEAM CALL CLI_USAGE| EXIT=0

// 无参数 = 原 GUI 行为；有 CLI 参数 = 隐藏窗口跑完再按退出码结束
IFEX $%&::CLI%=1,
{
    CALL @MAIN
    EXIT=%&::CLIEXIT%
}
CALL @MAIN
```

窗口端只改三处：

```wcs
_SUB MAIN,W640H480,MyTool,TEAM TIPS -| CALL WIN_CLOSE

    // ...原有控件定义...

    IFEX $%&::CLI%=1, ENVI @this.Visible=0! ENVI @this.Visible=1
    WAIT 0.9

    IFEX $%&::CLI%=1,
    {
        ENVI &::CLI_WINID=%&WinID%
        THREAD* CALL CLI_RUN
        EXIT _SUB
    }
_END
```

`CALL @MAIN` 是模态窗口消息循环；隐藏后仍然处理消息，`THREAD*` 里的构建代码可以更新
进度条、等待子进程。构建结束用 WM_CLOSE 关窗，而不是 `KILL \`。

## 2. 关窗与退出码（最容易踩的坑）

```wcs
_SUB CLI_RUN
    ENVI &::CLIEXIT=0
    CALL CLI_APPLY
    IFEX $%&::CLIEXIT%<>0, TEAM ENVI @@POSTMSG=%&::CLI_WINID%;0x0010;0;0| EXIT _SUB
    CALL BUILD
    ENVI @@POSTMSG=%&::CLI_WINID%;0x0010;0;0
_END

_SUB WIN_CLOSE *
    IFEX $%&::CLI%=1, EXIT _SUB   // CLI：让 CALL @MAIN 正常返回
    CALL KillMe                    // GUI：保持原来的清理/强杀逻辑
_END
```

- `ENVI @@POSTMSG=<窗口ID>;0x0010;0;0` 发 WM_CLOSE，窗口循环退出，`CALL @MAIN` 返回，
  顶层 `EXIT=<code>` 才能生效。
- 原来的关闭回调（常见写法 `TEAM TIPS -| CALL KillMe`）如果最终执行
  `KILL *force *tree *__PID`，会**直接杀进程**，后面的 `EXIT=` 不会执行，调用方永远拿到 0。
  所以 CLI 模式要跳过这段强杀。
- `THREAD` 里的 `EXIT=<n>` 只结束线程，不改进程退出码；进程码只能由主脚本最后的
  `EXIT=<n>` 决定。
- `EXIT 7`（空格）是无效语法，进程返回 1；必须写 `EXIT=7`。

## 3. 参数解析

`LOAD script.wcs a "b c"` 和编译后的 EXE 都把参数放在顶层 `%1..%n`：

```wcs
_SUB CLI_PARSE
    ENVI &::CLI=0
    ENVI &::CLIHELP=0
    ENVI &::CLICFG=
    ENVI &::CLISRC=
    ENVI &::CLIOUT=
    ENVI &::CLILOG=
    ENVI &::CLI_SETS=
    FIND $%1=, EXIT _SUB
    FIND $%1=--help, TEAM ENVI &::CLIHELP=1| EXIT _SUB
    ENVI &a1=%1
    LPOS* * &p=--,1,&a1
    IFEX $%&p%<>1, EXIT _SUB
    ENVI &::CLI=1
    CALL CLI_PAIR %1 %2
    CALL CLI_PAIR %3 %4
    CALL CLI_PAIR %5 %6
    // ...按需要展开到 %47 %48
_END

_SUB CLI_PAIR *
    ENVI &k=%~1
    FIND $%&k%=, EXIT _SUB
    ENVI &v=%~2
    FIND $%&k%=--config, ENVI &::CLICFG=%&v%
    FIND $%&k%=--src,    ENVI &::CLISRC=%&v%
    FIND $%&k%=--out,    ENVI &::CLIOUT=%&v%
    FIND $%&k%=--log,    ENVI &::CLILOG=%&v%
    FIND $%&k%=--set,    CALL CLI_ADD_SET "%&v%"
_END

_SUB CLI_ADD_SET *
    FIND $%~1=, EXIT _SUB
    SET< &::CLI_SETS=%&::CLI_SETS%%&NL%%~1
_END
```

要点：

- `%1..%n` **保留外层引号**，`%~1` 才去掉；所以 `CALL CLI_PAIR %1 %2` 能正确接收
  `--src "E:\path with spaces"`。
- `CALL Sub %*` 会按引号正确分组；`FORX * %*` 按空格硬切，`"a b"` 会变成两段。含空格
  路径不要用 `FORX * %*`。
- `%#` 是参数表项数（含脚本自身），不是用户参数个数；`%#%` 会多出一个字面 `%`。
- 参数很多时用“配置文件 + 少量覆盖参数”，不要把所有开关都做成 CLI flag。

## 4. 配置文件解析（key=value）

```wcs
_SUB CLI_LOADINI
    READ -UTF8 "%&::CLICFG%",**,&cfgTEXT
    FIND $%&cfgTEXT%=, READ "%&::CLICFG%",**,&cfgTEXT
    FORX *NL &cfgTEXT,&line,
    {
        MSTR -trim &line=%&line%
        STRL &n=%&line%
        IFEX $%&n%=0, EXIT -
        MSTR &c=1,1,%&line%
        FIND $[ '%&c%'='#' | '%&c%'=';' | '%&c%'='[' ], EXIT -
        MSTR -delims:== &k,&v=<1><2->%&line%
        MSTR -trim &k=%&k%
        MSTR -trim &v=%&v%
        MSTR -rq &v=%&v%
        FIND $%&k%=, EXIT -
        CALL CLI_SETOPT "%&k%" "%&v%"
    }
_END
```

- `MSTR -delims:== ... <2->` 用 `<2->` 而不是 `<2*>`：前者保留值里后续的 `=`
  （例如 `out=E:\a=b\x.exe`），后者会在第二个 `=` 处截断。
- `-trim` 不能和位置形式组合，必须分两步写。
- 去外层引号用 `MSTR -rq &v=%&v%`。
- `--set key=value` 可先存成换行列表（`SET< &::CLI_SETS=...`），再 `FORX *NL` 逐行套用。

布尔值统一成 0/1，直接在 key 分支里赋值：

```wcs
_SUB CLI_SETCHK *
    ENVI &b=%~2
    FIND $[ '%&b%'='1' | '%&b%'='true' | '%&b%'='yes' | '%&b%'='on' ], ENVI &b=1! ENVI &b=0
    FIND $%~1=admin,     ENVI &::CLI_C5=%&b%
    FIND $%~1=compat,    ENVI &::CLI_C6=%&b%
    FIND $%~1=modify,    ENVI &::CLI_CL=%&b%
    FIND $%~1=run,       ENVI &::CLI_C1=%&b%
_END
```

## 5. 控件状态与变量作用域

这是把 GUI 逻辑接到 CLI 上最容易出错的地方：

- 窗口里的 `%&Ctrl.Check%`、`%&Ctrl.isel%`、列表值是**控件状态**，不是普通 PE 变量。
  `ENVI &::Ctrl.Check=0` 不会改变它，读出来还是旧值；要用 `ENVI @&Ctrl.Check=0`。
- 同名控件变量会遮蔽 `&::` 的逐级回退。实测：`&::L1` 已赋值，工作线程里 `%&L1%`
  仍为空，必须写 `%&::L1%`，或先复制到工作线程本地：

```wcs
    // CLI_RUN 里，调用原构建函数前
    ENVI &L1=%&::L1%
    ENVI &L2=%&::L2%
    ENVI &C5.Check=%&::CLI_C5%
```

- 复选框的“期望值”建议另存到不冲突的名字（`&::CLI_C5`），在窗口存在时统一
  `ENVI @&C5.Check=%&::CLI_C5%`，再把同值复制给工作线程本地变量。原构建函数读
  `%&C5.Check%` 时才会拿到 CLI 的值。
- `LIST` 控件在隐藏窗口里不会自动把值写回同名变量；CLI 路径直接传自己的变量，
  不要依赖控件选择。

## 6. 日志

GUI 子系统程序没有可用 stdout，`WRIT -` 在管道里收不到。CLI 模式写文件：

```wcs
_SUB CLI_LOG *
    FIND $%&::CLILOG%<>, WRIT-UTF8 "%&::CLILOG%",$+0,%~1
_END

// 初始化
FIND $%&::CLILOG%<>,
{
    FILE -force "%&::CLILOG%"
    WRIT-UTF8 "%&::CLILOG%",$+0,[INFO] build start
}
```

错误路径写 `[ERROR] ...`，成功写 `[OK] <out> <bytes>`，调用方读日志 + 退出码双重判断。
`LOGS * <file>` 也能落盘，但显式 `WRIT-UTF8` 更容易被流水线解析。

## 7. 构建函数里的提示框

原函数里的 `MESS`、`TIPS`、`MESS+icon6` 在无人值守时会阻塞。做法：

- 把错误信息先存到变量（如 `&::MakeErrText`），CLI 分支只写日志并设退出码，GUI 分支
  才执行原来的 `MESS`。
- 构建主流程末尾统一分流：

```wcs
FIND $%&::MakeErr%=,
{
    IFEX "%&L2%", CALL CLI_OK! CALL CLI_FAIL 1 "输出文件不存在"
}!
{
    CALL CLI_FAIL 1 "%&::MakeErrText%"
}
EXIT _SUB
```

## 8. 验证

```bash
# 1) 解析/帮助路径：应快速返回 0
bin/PECMD64-cli.exe LOAD cli.wcs --help; echo $?

# 2) 错误路径：不存在的 src 应返回 2，并写 [ERROR]
bin/PECMD64-cli.exe LOAD cli.wcs --src Z:\nope --out out.exe --log x.log; echo $?

# 3) 成功路径：检查日志 [OK]、输出文件存在、退出码 0
```

Windows/PowerShell 调用 GUI 子系统 exe：

```powershell
$p = Start-Process -FilePath .\builder.exe `
    -ArgumentList '--config "p.ini" --src "E:\a b" --out "E:\c d.exe"' `
    -PassThru -Wait
$p.ExitCode
```

`Start-Process -ArgumentList` 传的是**一个字符串**，含空格路径必须自己加引号。

## 9. 检查清单

- [ ] 无参数启动仍是原 GUI，行为不变
- [ ] `--help` 不创建窗口、立即返回 0
- [ ] 参数错误返回 2，构建失败返回 1，成功返回 0
- [ ] 隐藏窗口仍能处理 7z/安装器等子进程的进度消息
- [ ] 关窗走 WM_CLOSE，关闭回调在 CLI 下不执行强杀
- [ ] 所有输出写文件日志，不依赖 stdout
- [ ] 控件状态用 `ENVI @` 改，工作线程用本地变量或 `&::` 显式读取
