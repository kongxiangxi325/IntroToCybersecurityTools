# Lab11　C 语言输入输出与 Bomb Lab 第一关精讲

本实验分两部分：先在 Kali 中掌握 C 语言的两种基本输入方式——用 `scanf` 从键盘读入数据、用 `fopen`/`fgets`/`fclose` 读取文本文件；再把 `bomb` 第一关（`phase_1`）的全部 8 条机器指令逐条拆解清楚，把 Lab9 的栈帧知识与 Lab10 的拆弹过程彻底打通。

在课程仓库本人的 `学号姓名/` 下创建 `Lab11/imgs/`，复制本手册到个人 `Lab11/`，在副本中填写本人代码与记录。最终提交**填写后的报告和三张截图，共 4 个文件**。完整目录树见文末“文件提交与截止时间”。

> 本人姓名、10 位学号：彭奥，2026010022

## 一、C 语言的两种输入：`scanf` 与读取文本文件

在 Kali 终端先建好本实验目录，并把本目录提供的 `bomb` 和 `bomb.c` 放进去（若 `~/Lab10/` 已有 `bomb` 与 `answers.txt`，可直接复制过来）：

```bash
mkdir -p ~/Lab11
cd ~/Lab11
cp ~/Lab10/bomb ~/Lab10/bomb.c ~/Lab10/answers.txt ~/Lab11/
chmod +x ~/Lab11/bomb
```

### 1.1 用 `scanf` 从键盘读取数据

Lab8、Lab9 里的变量值都是直接写在 C 源码里的；如果要让程序运行时从键盘接收输入，可以使用 `<stdio.h>` 里的 `scanf`。下面分三小步掌握它的用法，每一小步都可以直接在 Kali 里编译运行。

#### 第一步：先只读入一个整数（认识 `%d` 和 `&`）

```c
#include <stdio.h>

int main(void) {
    int x = 0;
    printf("请输入一个整数：");
    scanf("%d", &x);
    printf("你输入的是：%d\n", x);
    return 0;
}
```

对比代码里的 `printf` 和 `scanf`：

- `printf("%d\n", x)` 只是把 `x` 的值**拿出来打印**，所以直接写 `x`；
- `scanf("%d", &x)` 要把从键盘读到的数字**写进 `x` 所在的内存**，所以必须在变量名前加取地址符 `&`，把 `x` 的内存地址交给 `scanf`。`%d` 表示按十进制整数解析。

#### 第二步：读入多个数据，以及读入字符串（认识 `%s` 与长度限制）

如果需要一次读两个整数，把两个 `%d` 用空格隔开即可；输入时用空格或回车分隔两个数都能正常读取：

```c
int a = 0, b = 0;
scanf("%d %d", &a, &b);
```

如果要读一个不含空格的字符串（例如学号或单词），使用字符数组和 `%s`：

```c
char id[16];
scanf("%15s", id);
```

这里有两点和读整数不同：

1. **数组名 `id` 前面不加 `&`**：和 Lab9 把字符数组传给 `strcmp` 一样，数组名 `id` 在传参时本身就代表首字符地址 `&id[0]`。
2. **建议写成 `%15s` 而不是 `%s`**：`char id[16]` 最多放 15 个可见字符加 1 个结尾符 `'\0'`，加上数字 `15` 就能限制 `scanf` 最多只读 15 个字符，避免输入过长写到数组外面。

#### 第三步：检查 `scanf` 的返回值（发现输错格式）

如果程序写着 `scanf("%15s %d %d", id, &a, &b);`，但用户在整数的位置不小心输入了字母（例如 `2026000001 abc 30`），`scanf` 读到 `abc` 就会停下。这时怎样知道有没有读全？

`scanf` 有一个整数返回值，表示本次**实际成功读到的项数**。上例期待读 3 项，全对时返回 `3`，输错成 `2026000001 abc 30` 时只成功读了第 1 项，返回 `1`。把三小步合起来，就是一段健壮的键盘输入程序：

```c
#include <stdio.h>

int main(void) {
    char id[16];
    int a = 0, b = 0;

    printf("请输入学号和两个整数（空格分隔）：");
    int count = scanf("%15s %d %d", id, &a, &b);
    if (count != 3) {
        printf("输入格式有误，只成功读入 %d 项\n", count);
        return 1;
    }

    printf("学号：%s，两数之和：%d\n", id, a + b);
    return 0;
}
```

### 1.2 用 `fopen`、`fgets`、`fclose` 读取文本文件

在 [bomb.c](../../homework/Lab11/bomb.c) 里，当程序以 `./bomb answers.txt` 启动时，它通过 `infile = fopen(argv[1], "r");` 打开本地文本文件再按行读取。用 C 语言读取一个 TXT 文件同样分三小步理解。

#### 第一步：最小例子——打开、读一行、打印、关闭

先在 Kali 终端创建一个只有一行的文本文件：

```bash
printf 'hello\n' > note.txt
```

下面这段程序只做最基本的四件事：打开文件、读出一行、打印出来、关闭文件。

```c
#include <stdio.h>

int main(void) {
    FILE *fp = fopen("note.txt", "r");   /* 1. 以只读方式打开文件 */
    char line[64];
    fgets(line, sizeof(line), fp);       /* 2. 从文件读入一行 */
    printf("读到的内容：%s", line);       /* 3. 打印到屏幕 */
    fclose(fp);                          /* 4. 关闭文件 */
    return 0;
}
```

四个关键点：

- `fopen("note.txt", "r")`：`"r"` 表示 read（只读），打开成功后返回一个 `FILE *` 文件指针 `fp`；
- `fgets(line, sizeof(line), fp)`：从 `fp` 读入一行放进 `line`。第二个参数 `sizeof(line)`（这里是 64）限制最多读入 63 个字符并自动补 `'\0'`，防止一行太长写越界；
- `fclose(fp)`：读完后关闭文件。

#### 第二步：加上“文件打不开”和“空文件”的保护

如果文件名写错或 `note.txt` 不存在，`fopen` 会返回 `NULL`（空指针）；直接把 `NULL` 传给 `fgets` 会导致程序崩溃（段错误）。如果文件是空的，`fgets` 也会返回 `NULL`。所以实际写代码时要补上两句判断：

```c
FILE *fp = fopen("note.txt", "r");
if (fp == NULL) {
    printf("无法打开 note.txt\n");
    return 1;
}

char line[64];
if (fgets(line, sizeof(line), fp) == NULL) {
    printf("note.txt 是空文件\n");
    fclose(fp);
    return 1;
}
```

#### 第三步：去掉行尾的换行符，方便用 `strcmp` 比较

回头看第一步的 `printf("读到的内容：%s", line);`：格式串里并没有写 `\n`，屏幕输出却自动换行了。原因是 `fgets` 会把文件行尾的换行符 `'\n'` 也一起读进数组——文件里写的是 `hello`，数组 `line` 里实际存的是：

```text
'h'  'e'  'l'  'l'  'o'  '\n'  '\0'
```

如果直接拿它和 `"hello"` 做 `strcmp`，会因为多了一个 `'\n'` 而判定**不相等**。解决办法很直接：先用 `<string.h>` 的 `strlen(line)` 算出长度，如果最后一个字符是 `'\n'`，就把它改成 `'\0'`：

```c
size_t len = strlen(line);
if (len > 0 && line[len - 1] == '\n') {
    line[len - 1] = '\0';
}
```

把上面三步合起来，就是完整的读文件程序：

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    FILE *fp = fopen("note.txt", "r");
    if (fp == NULL) {
        printf("无法打开 note.txt\n");
        return 1;
    }

    char line[64];
    if (fgets(line, sizeof(line), fp) == NULL) {
        printf("note.txt 是空文件\n");
        fclose(fp);
        return 1;
    }
    fclose(fp);

    size_t len = strlen(line);
    if (len > 0 && line[len - 1] == '\n') {
        line[len - 1] = '\0';
    }

    printf("去掉换行后的第一行：%s\n", line);
    return 0;
}
```

## 二、用逆向倒推思路读懂 `bomb` 的 `main` 与第一关（`phase_1`）

读真实程序的反汇编时，不必从第一行硬背到最后一行。更实用的做法是**先找目标位置，再顺着“因为什么，所以什么”一路向上倒推**。

下面把本节反复用到的寄存器先列成一张速查表；后文每出现一次寄存器，也都会顺手提醒它的用途，不必死记硬背。

| 寄存器（64 位 / 32 位） | 干什么用 | 本节常见场景 |
| :--- | :--- | :--- |
| `rip` | **指令指针**：永远指向 CPU 下一条要执行的指令地址 | `je`、`call`、`ret` 都在改写 `rip` |
| `rsp` | **栈顶指针**：永远指向当前栈最顶端的内存地址（**不是**参数寄存器） | `call` 压栈、`sub/add rsp, 0x8` 对齐、`ret` 弹栈 |
| `rdi` / `edi` | **第 1 个参数寄存器** | `main` 的 `argc`、`fopen` 的文件名、`phase_1` 和 `strings_not_equal` 的用户输入地址 |
| `rsi` / `esi` | **第 2 个参数寄存器** | `main` 的 `argv`、`fopen` 的 `"r"`、`strings_not_equal` 的对照字符串地址 |
| `rdx`、`rcx` | **第 3、第 4 个参数寄存器** | 报错打印函数传参 |
| `rax` / `eax` | **函数返回值寄存器**（也常作临时算术寄存器） | `fopen` 返回 `FILE *`、`read_line` 返回输入地址、`strings_not_equal` 返回 `0` 或 `1` |
| `rbx` | **通用保存寄存器**（调用其他函数后必须保持原值） | `main` 用它备份 `argv`，防止调用 `fopen` 时弄丢 |
| `ZF`（标志位） | **零标志（Zero Flag）**：上一条比较或测试结果为 0 时置 `1`，否则为 `0` | `test eax, eax` 设置 `ZF`，下一条 `je` 看 `ZF` 决定是否跳转 |

> 小规律：以 `e` 开头的 `eax`、`edi`、`esi` 是对应 64 位寄存器 `rax`、`rdi`、`rsi` 的**低 32 位**。在 x86-64 上，往 32 位寄存器写入数值时，CPU 会自动把高 32 位全部清零。

### 2.1 先看 `main` 的反汇编：从 `phase_defused` 锁定 `phase_1`

在 `~/Lab11/` 启动 GDB，停在 `main` 入口并反汇编：

```bash
cd ~/Lab11
gdb -q ./bomb
```

在 `(gdb)` 中输入（先用带参数文件的 `run answers.txt` 启动，也可以在后面改用 `run` 从键盘输入测试）：

```gdb
set pagination off
set disassembly-flavor intel
break *main
run answers.txt
disassemble main
display/i $pc
```

下面是 `main` 从入口（`+0`）到第一关通过提示（`+169`）的完整反汇编（从 `+174` 开始只是把第一关的套路依次重复给 `phase_2`～`phase_6`，最后在 `+304`～`+310` 返回）：

```asm
Dump of assembler code for function main:
   0x0000000000400da0 <+0>:     push   rbx
   0x0000000000400da1 <+1>:     cmp    edi,0x1
   0x0000000000400da4 <+4>:     jne    0x400db6 <main+22>
   0x0000000000400da6 <+6>:     mov    rax,QWORD PTR [rip+0x20299b]        # 0x603748 <stdin@@GLIBC_2.2.5>
   0x0000000000400dad <+13>:    mov    QWORD PTR [rip+0x2029b4],rax        # 0x603768 <infile>
   0x0000000000400db4 <+20>:    jmp    0x400e19 <main+121>
   0x0000000000400db6 <+22>:    mov    rbx,rsi
   0x0000000000400db9 <+25>:    cmp    edi,0x2
   0x0000000000400dbc <+28>:    jne    0x400df8 <main+88>
   0x0000000000400dbe <+30>:    mov    rdi,QWORD PTR [rsi+0x8]
   0x0000000000400dc2 <+34>:    mov    esi,0x4022b4
   0x0000000000400dc7 <+39>:    call   0x400c10 <fopen@plt>
   0x0000000000400dcc <+44>:    mov    QWORD PTR [rip+0x202995],rax        # 0x603768 <infile>
   0x0000000000400dd3 <+51>:    test   rax,rax
   0x0000000000400dd6 <+54>:    jne    0x400e19 <main+121>
   0x0000000000400dd8 <+56>:    mov    rcx,QWORD PTR [rbx+0x8]
   0x0000000000400ddc <+60>:    mov    rdx,QWORD PTR [rbx]
   0x0000000000400ddf <+63>:    mov    esi,0x4022b6
   0x0000000000400de4 <+68>:    mov    edi,0x1
   0x0000000000400de9 <+73>:    call   0x400c00 <__printf_chk@plt>
   0x0000000000400dee <+78>:    mov    edi,0x8
   0x0000000000400df3 <+83>:    call   0x400c20 <exit@plt>
   0x0000000000400df8 <+88>:    mov    rdx,QWORD PTR [rsi]
   0x0000000000400dfb <+91>:    mov    esi,0x4022d3
   0x0000000000400e00 <+96>:    mov    edi,0x1
   0x0000000000400e05 <+101>:   mov    eax,0x0
   0x0000000000400e0a <+106>:   call   0x400c00 <__printf_chk@plt>
   0x0000000000400e0f <+111>:   mov    edi,0x8
   0x0000000000400e14 <+116>:   call   0x400c20 <exit@plt>
   0x0000000000400e19 <+121>:   call   0x4013a2 <initialize_bomb>
   0x0000000000400e1e <+126>:   mov    edi,0x402338
   0x0000000000400e23 <+131>:   call   0x400b10 <puts@plt>
   0x0000000000400e28 <+136>:   mov    edi,0x402378
   0x0000000000400e2d <+141>:   call   0x400b10 <puts@plt>
   0x0000000000400e32 <+146>:   call   0x40149e <read_line>
   0x0000000000400e37 <+151>:   mov    rdi,rax
   0x0000000000400e3a <+154>:   call   0x400ee0 <phase_1>
   0x0000000000400e3f <+159>:   call   0x4015c4 <phase_defused>
   0x0000000000400e44 <+164>:   mov    edi,0x4023a8
   0x0000000000400e49 <+169>:   call   0x400b10 <puts@plt>
```

先用下表快速扫一眼 `main` 的前半段（`+0`～`+141`），确认它对应的就是第一部分学过的“确定输入来源 + 打开文件 + 打印欢迎语”：

| 偏移范围 | 对应 `bomb.c` 做了什么 | 关键寄存器与函数调用 |
| :--- | :--- | :--- |
| `+0`～`+20` | 判断 `argc == 1`，成立则 `infile = stdin` | `edi`（第 1 参数 `argc`）与 `1` 比较；`rax`（临时寄存器）把 `stdin` 存入 `infile` |
| `+22`～`+54` | 判断 `argc == 2`，调用 `fopen(argv[1], "r")` 并判 `NULL` | `rbx` 备份 `argv`；`rdi`（第 1 参数）传 `argv[1]`、`esi`（第 2 参数）传 `"r"`；`rax` 接回 `FILE *` 并 `test rax, rax` |
| `+56`～`+116` | 文件打不开或参数过多时报错并 `exit(8)` | `edi`、`esi`、`rdx`、`rcx`（第 1～4 参数）传参调 `__printf_chk`；`edi = 8` 调 `exit` |
| `+121`～`+141` | 初始化炸弹并打印两行欢迎语 | 调用 `initialize_bomb`；两次用 `edi`（第 1 参数）传字符串地址调 `puts` |

接着重点看 `+146`～`+169` 这 6 条指令，这就是逆向倒推的起点：

```asm
0x0000000000400e32 <+146>: call   0x40149e <read_line>
0x0000000000400e37 <+151>: mov    rdi,rax
0x0000000000400e3a <+154>: call   0x400ee0 <phase_1>
0x0000000000400e3f <+159>: call   0x4015c4 <phase_defused>
0x0000000000400e44 <+164>: mov    edi,0x4023a8
0x0000000000400e49 <+169>: call   0x400b10 <puts@plt>
```

**第一步推理（在 `main` 中确定目标函数）**：

1. **因为**我们在 `<main+159>`（`0x400e3f`）看到了 `call phase_defused`（记录解除炸弹），紧接着 `<main+164>`～`<main+169>` 把 `0x4023a8`（用 `x/s 0x4023a8` 可看到 `"Phase 1 defused. How about the next one?"`）放进**第 1 参数寄存器 `edi`** 并调用 `puts@plt` 输出通关提示，**所以**我们的最终目标就是让程序顺利执行到 `0x400e3f`。
2. **因为**紧贴在 `0x400e3f` 正上方的一条指令是 `<main+154>: call 0x400ee0 <phase_1>`，而且 `call` 指令会把下一条地址 `0x400e3f` 压到栈顶，等被调用函数执行 `ret` 时再弹回**指令指针寄存器 `rip`**，**所以**只要 `phase_1` 内部不引爆炸弹并正常 `ret` 返回，程序就一定会落到 `0x400e3f` 解除第一关。
3. **因为**想知道 `phase_1` 怎样才能正常返回而不是引爆炸弹，**所以**下一步立刻反汇编 `phase_1`。

### 2.2 倒推 `phase_1` 的 8 条指令：从 `explode_bomb` 一路追到两个参数

在 GDB 中输入 `disassemble phase_1`，可以看到 `phase_1` 一共只有 8 条指令：

```asm
Dump of assembler code for function phase_1:
   0x0000000000400ee0 <+0>:     sub    rsp,0x8
   0x0000000000400ee4 <+4>:     mov    esi,0x402400
   0x0000000000400ee9 <+9>:     call   0x401338 <strings_not_equal>
   0x0000000000400eee <+14>:    test   eax,eax
   0x0000000000400ef0 <+16>:    je     0x400ef7 <phase_1+23>
   0x0000000000400ef2 <+18>:    call   0x40143a <explode_bomb>
   0x0000000000400ef7 <+23>:    add    rsp,0x8
   0x0000000000400efb <+27>:    ret
End of assembler dump.
```

先纠正一个常见误解：指令左边尖括号里的 `<+0>`、`<+4>`、`<+18>` **不是行号**，而是**这条指令距离函数开头 `0x400ee0` 相隔的字节数**。例如 `0x400ef2 - 0x400ee0 = 0x12 = 18`，所以 `<+18>` 是 `phase_1` 的第 6 条指令，不是“第 18 行”。

下面严格按“因为什么，所以什么”从后往前倒推，把这 8 条指令全部打通。

#### 倒推第 1 步：盯住最危险的 `<+18>`——`call explode_bomb`

```asm
0x0000000000400ef2 <+18>: call 0x40143a <explode_bomb>
```

**因为**偏移 `<+18>` 处调用了 `explode_bomb`，一旦**指令指针寄存器 `rip`** 落到这里，炸弹就会引爆并直接退出程序，后面的 `<+23>: add rsp, 0x8` 和 `<+27>: ret` 永远没机会执行，**所以**我们的核心问题变成了：**必须跳过 `<+18>`，直接落到 `<+23>` 返回 `main`**。

#### 倒推第 2 步：往上看 `<+16>`——`je 0x400ef7 <phase_1+23>`

```asm
0x0000000000400ef0 <+16>: je 0x400ef7 <phase_1+23>
```

紧挨在 `call explode_bomb` 正上方的是一条条件跳转指令 `je`（jump if equal / zero，相等或为零时跳转），它要跳去的目标正好是 `0x400ef7 <phase_1+23>`（跳过 `<+18>`，直达收尾返回）。

这里千万不要把跳转方向记反：

- **如果零标志 `ZF = 1`**：`je` **发生跳转**，把**指令指针寄存器 `rip`** 直接改成 `0x400ef7`，安全跳过 `explode_bomb`，随后 `ret` 回到 `main+159` 执行 `phase_defused`；
- **如果零标志 `ZF = 0`**：`je` **不跳转**，**指令指针寄存器 `rip`** 顺序走到紧接其后的 `0x400ef2 <+18>`，掉进 `call explode_bomb` 引爆炸弹。

**因为**只有 `je` 跳转才能绕开 `explode_bomb`，而 `je` 只在零标志 **`ZF = 1`** 时才跳转，**所以**我们必须想办法让执行到 `<+16>` 这一刻的 **`ZF` 等于 `1`**。

#### 倒推第 3 步：往上看 `<+14>`——`test eax, eax`

```asm
0x0000000000400eee <+14>: test eax,eax
```

是谁在决定 `ZF` 是 `0` 还是 `1`？往上看紧贴着 `je` 的 `<+14>`：`test eax, eax`。

先记住 `eax` 的身份：**`eax` 是 64 位返回值寄存器 `rax` 的低 32 位，专门用来存放刚刚调用完的函数返回的 32 位整数**。`test eax, eax` 对 `eax` 和它自己做按位与运算（`eax & eax`），**不修改 `eax` 本身的值**，只把结果是否为零记到零标志 `ZF` 里：

- 如果 `eax` 非零（例如 `eax = 1`），`1 & 1 = 1 ≠ 0`，于是 **`ZF = 0`** → 下一条 `je` 不跳 → 引爆；
- 如果 `eax` 等于 `0`，`0 & 0 = 0`，于是 **`ZF = 1`** → 下一条 `je` 跳到 `<+23>` → 安全通过。

（它和 Lab9 见过的 `cmp eax, 0x0` 判零效果完全一致，只是机器码更短。）

**因为** `test eax, eax` 只有在**返回值寄存器 `eax` 等于 `0`** 时才会把零标志 `ZF` 置 `1`，**所以**我们必须让执行到 `<+14>` 时的 **`eax` 等于 `0`**。

#### 倒推第 4 步：往上看 `<+9>`——`call strings_not_equal`

```asm
0x0000000000400ee9 <+9>: call 0x401338 <strings_not_equal>
```

**返回值寄存器 `eax`** 里的值是从哪来的？往上看 `<+9>`，刚调用完 `strings_not_equal`。

从函数名就能看出它的语义——“两个字符串是否**不相等**”：

- 当两个字符串**不相等**时，“不相等”为真，函数在**返回值寄存器 `eax`** 中返回 `1`；
- 当两个字符串**完全相等**时，“不相等”为假，函数在**返回值寄存器 `eax`** 中返回 `0`。

（`call` 指令本身也会把下一条指令地址 `0x400eee` 压入**栈顶指针 `rsp`** 指向的位置，等 `strings_not_equal` 跑完再用 `ret` 弹回**指令指针 `rip`**，确保程序回到 `<+14>`。）

**因为**只有 `strings_not_equal` 判定两串相等才会让**返回值寄存器 `eax = 0`**，从而让 `test` 置 **`ZF = 1`**，让 `je` 跳过 `explode_bomb`，**所以**我们下一步必须查清楚：**传给 `strings_not_equal` 的两个字符串参数分别是什么？**

#### 倒推第 5 步：往上看 `<+4>` 与 `<+0>`，再追回 `main`——找齐两个参数寄存器 `rdi` 和 `rsi`

在 Linux x86-64 调用约定里，调用任何函数传参数时位置都是固定的：

- **第 1 个参数放在寄存器 `rdi`**（低 32 位叫 `edi`）；
- **第 2 个参数放在寄存器 `rsi`**（低 32 位叫 `esi`）。

顺着 `<+9>` 往上看：

1. **先看 `<+4>`：找到第 2 个参数（放在 `rsi` / `esi` 里）**

   ```asm
   0x0000000000400ee4 <+4>: mov esi,0x402400
   ```

   **因为**这条指令把只读数据区固定地址 `0x402400` 写入了**第 2 参数寄存器 `esi`（同时把 64 位 `rsi` 的高 32 位清零）**，**所以** `strings_not_equal` 收到的第 2 个字符串就是内存 `0x402400` 处存放的文字。在 GDB 中输入 `x/s 0x402400`，直接读出：

   ```text
   "Border relations with Canada have never been better."
   ```

2. **再看 `<+0>`：特别注意 `rsp` 不是参数寄存器**

   ```asm
   0x0000000000400ee0 <+0>: sub rsp,0x8
   ```

   不要把 `rsp` 误当成传给 `strings_not_equal` 的另一个参数。**`rsp` 是栈顶指针寄存器，只负责记录栈顶地址，不负责传参。**

   为什么 `phase_1` 开头要把**栈顶指针 `rsp`** 减 8？**因为** `main+154` 执行 `call phase_1` 时向栈顶压入了 8 字节返回地址 `0x400e3f`，导致 `rsp` 末位变成了 `8`（不再是 16 的倍数），而 x86-64 调用约定要求执行 `call` 之前 `rsp` 必须是 16 字节对齐的，**所以** `phase_1` 在内部调用 `strings_not_equal` 之前，先用 `sub rsp, 0x8` 把栈顶再向下移 8 字节凑齐 16 字节对齐。

3. **那第 1 个参数（`rdi`）在哪里？回到 `main` 往上看两行**

   ```asm
   0x0000000000400e32 <+146>: call 0x40149e <read_line>
   0x0000000000400e37 <+151>: mov  rdi,rax
   0x0000000000400e3a <+154>: call 0x400ee0 <phase_1>
   ```

   **因为** `main+146` 调用 `read_line` 读入你输入的那一行文字，并把首字符地址通过**返回值寄存器 `rax`** 交回；紧接着 `main+151` 执行 `mov rdi, rax`，把这个地址放进了**第 1 参数寄存器 `rdi`**；而进入 `phase_1` 之后，`<+0>` 和 `<+4>` 都没有改写 `rdi`，**所以**调用 `strings_not_equal` 时，**第 1 参数寄存器 `rdi`** 里装着的正是你输入的那行字符串。

至此，整条倒推链完全闭合：

> **因为**要让 `strings_not_equal(rdi, rsi)` 判定两串相等 → 才能让**返回值寄存器 `eax = 0`** → 才能让 `test eax, eax` 置零标志 **`ZF = 1`** → 才能让 `je` 跳过 `call explode_bomb` → **所以**我们输入的内容（`rdi` 指向的字符串）必须与 `0x402400`（`rsi` 指向的字符串）一字不差，即 `"Border relations with Canada have never been better."`。

#### 倒推收尾：看清 `<+23>` 和 `<+27>` 怎样把程序送回 `main+159`

```asm
0x0000000000400ef7 <+23>: add rsp,0x8
0x0000000000400efb <+27>: ret
```

假定刚进入 `phase_1` 时**栈顶指针 `rsp = 0x1008`**，栈上布局如下：

| 示意地址 | 宽度 | 存放内容 |
| :--- | :--- | :--- |
| `0x1008～0x100f` | 8 字节 | 返回 `main+159` 的地址 `0x400e3f`（小端序 `3f 0e 40 00 00 00 00 00`） |
| `0x1000～0x1007` | 8 字节 | `<+0>` 的 `sub rsp, 0x8` 预留的对齐空槽 |
| `0x0ff8～0x0fff` | 8 字节 | `<+9>` 的 `call strings_not_equal` 临时存放返回地址 `0x400eee` 的位置 |

- **因为**开头 `<+0>` 用 `sub rsp, 0x8` 把**栈顶指针 `rsp`** 从 `0x1008` 减到了 `0x1000`，**所以** `je` 跳过炸弹来到 `<+23>` 后，必须先执行 `add rsp, 0x8` 把 `rsp` 加回 `0x1008`，重新对准保存着返回地址 `0x400e3f` 的那 8 个字节（否则直接 `ret` 会把对齐空槽里的垃圾数据当地址跳飞）。
- **因为** `<+27>` 的 `ret` 指令会从当前**栈顶指针 `rsp`** 指向的 8 字节中取出 `0x0000000000400e3f` 装入**指令指针寄存器 `rip`**，并把 `rsp` 加 8 升到 `0x1010`，**所以**程序精准回到 `main+159`（`0x400e3f`）调用 `phase_defused`，接着在 `main+169` 打印：

```text
Phase 1 defused. How about the next one?
```

### 2.3 用 GDB 单步把整条推理链亲眼验证一遍

在当前 GDB 会话里（或重新 `gdb -q ./bomb`），先执行下面几条命令停在 `phase_1` 入口：

```gdb
delete breakpoints
set disassembly-flavor intel
break *phase_1
run
```

提示出现后先输入你自己的 **10 位学号**（错误输入）并回车，停在 `0x400ee0` 后依次输入：

```gdb
display/i $pc
info registers rsp rdi
x/s $rdi
x/gx $rsp
x/8bx $rsp
```

**第一轮：验证错误输入（键盘输入本人 10 位学号）**

1. 停在 `0x400ee0` 后核对入口状态：`rdi`（第 1 参数寄存器）指向你的学号，`rsp`（栈顶指针）指向 `0x0000000000400e3f`（小端字节 `3f 0e 40 00 00 00 00 00`）。
2. 连按两次 `ni` 越过 `sub rsp, 0x8` 和 `mov esi, 0x402400`，输入 `x/s $rsi` 查看对照字符串。
3. 再连按两次 `ni` 走过 `call strings_not_equal` 和 `test eax, eax`，输入 `print $eax`（应为 `1`）与 `info registers eflags`（没有 `ZF`）。
4. 再按一次 `ni`，确认 `je` 没有跳转，箭头落到 `0x400ef2 <+18>: call explode_bomb`。

**第二轮：验证正确输入（`run answers.txt`）**

1. 输入 `run answers.txt`（询问重跑时输 `y`），再次停在 `phase_1` 入口。
2. 单步走过 `test eax, eax` 后，查看 `print $eax`（应为 `0`）与 `info registers eflags`（出现 `ZF`）。
3. 按 `ni` 确认 `je` 跳过爆炸直接来到 `0x400ef7 <+23>`；再按 `ni` 走过 `add rsp, 0x8`，执行 `x/gx $rsp` 确认栈顶重新指回 `0x400e3f`。
4. 在 `ret` 处按一次 `si` 并执行 `x/2i $rip`，确认回到 `main+159` 的 `call phase_defused`。

## 三、本人作业

完成以下三项动手任务，将本人的代码、截图和记录填入本节对应位置。

### 任务 1：用 `scanf` 接收键盘输入并校验返回值

在 `~/Lab11/` 中编写并编译 `scanf_task.c`，实现以下要求：

1. 提示用户从键盘输入 **1 个字符串（本人学号，使用宽度限制如 `%15s`）和 2 个整数**，用 `scanf` 读取。
2. 检查 `scanf` 的返回值：
   - 若不等于 `3`，输出包含实际读入项数的错误提示并返回 `1`；
   - 若等于 `3`，输出本人学号、两个整数以及它们的和与乘积（自行决定输出格式），返回 `0`。
3. 用 `gcc -Wall -Wextra -o scanf_task scanf_task.c` 编译（确认无警告），在终端中分别测试两组输入：
   - **正确输入**：输入本人 10 位学号和两个整数（例如 `2026000001 12 30`）；
   - **错误输入**：输入本人学号后，故意把整数写成字母（例如 `2026000001 abc 30`），验证程序能靠返回值识别错误。

将包含编译命令和两次运行结果的终端截图保存为 `imgs/lab11_scanf.png`，并把本人源码贴在下方代码块中：

```c
#include <stdio.h>

int main(void) {
    char id[16];
    int a = 0, b = 0;

    printf("请输入学号和两个整数（空格分隔）：");

    /* scanf 的返回值是本次实际成功读入的项数，期望读到 3 项 */
    int count = scanf("%15s %d %d", id, &a, &b);
    if (count != 3) {
        printf("输入格式有误，只成功读入 %d 项\n", count);
        return 1;
    }

    printf("学号：%s\n", id);
    printf("第一个整数：%d，第二个整数：%d\n", a, b);
    printf("和：%d\n", a + b);
    printf("积：%d\n", a * b);
    return 0;
}
```

![scanf 键盘输入与返回值检查运行结果](imgs/lab11_scanf.png)

### 任务 2：用 C 语言读取文本文件并实现“迷你第一关”

参照 `bomb.c` 与 1.2 节，在 `~/Lab11/` 中编写 `file_task.c`（以及测试文件 `secret.txt`），实现一个用文件做输入的简化版“第一关”：

1. 在 Kali 终端新建 `secret.txt`（用 `printf 'ID-你的10位学号\n' > secret.txt`，确保行尾只有 `\n`）。
2. 在 `file_task.c` 中：
   - 用 `fopen("secret.txt", "r")` 打开文件，先判断 `fp == NULL`（文件不存在时打印错误提示并返回 `1`）；
   - 用 `fgets(line, sizeof(line), fp)` 读入一行，按 1.2 第三步的方法去掉行尾的 `'\n'`；
   - 用 `fclose(fp)` 关闭文件；
   - 用 `strcmp(line, expected)` 将读到的内容与程序内写好的预期字符串（含本人学号）比对：一致输出 `PASS`，不一致输出 `WRONG`。
3. 用 `gcc -Wall -Wextra -o file_task file_task.c` 编译，依次测试三种情况：
   - `secret.txt` 内容匹配 → 输出 `PASS`；
   - 修改 `secret.txt` 使其不匹配 → 输出 `WRONG`；
   - 临时改名或删掉 `secret.txt`（如 `mv secret.txt secret.bak`）→ 触发 `fp == NULL` 报错分支（测完可改回）。

将包含编译命令和上述三种情况输出的终端截图保存为 `imgs/lab11_file.png`，并把本人源码贴在下方代码块中：

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    /* 程序内写好的预期内容：ID- 加上本人 10 位学号 */
    const char *expected = "ID-2026010022";

    /* 1. 以只读方式打开 secret.txt，并判断是否打开成功 */
    FILE *fp = fopen("secret.txt", "r");
    if (fp == NULL) {
        printf("无法打开 secret.txt，请检查文件是否存在\n");
        return 1;
    }

    /* 2. 读入一行，同时判断是否读到内容 */
    char line[64];
    if (fgets(line, sizeof(line), fp) == NULL) {
        printf("secret.txt 是空文件\n");
        fclose(fp);
        return 1;
    }

    /* 3. 关闭文件 */
    fclose(fp);

    /* 4. 去掉 fgets 一起读进来的行尾换行符，才能用于 strcmp 比较 */
    size_t len = strlen(line);
    if (len > 0 && line[len - 1] == '\n') {
        line[len - 1] = '\0';
    }

    printf("从 secret.txt 读到：%s\n", line);

    if (strcmp(line, expected) == 0) {
        printf("PASS\n");
        return 0;
    }

    printf("WRONG\n");
    return 1;
}
```

![C 语言读取文件与字符串比对运行结果](imgs/lab11_file.png)

### 任务 3：`phase_1` 8 条指令 GDB 双路径复盘

在 `~/Lab11/` 用 GDB（`break *phase_1`）对 `bomb` 分别走完错误输入和正确输入两轮单步调试：

1. **第一轮（错误输入）**：直接 `run`，在提示后从键盘输入**本人 10 位学号**。停在 `phase_1` 后用 `ni` 走过 `call strings_not_equal` 和 `test eax, eax`，查看并记录 `x/s $rdi`、`print $eax`、`info registers eflags` 中的 `ZF` 以及执行 `je` 后的 `$rip`（停在 `call explode_bomb` 即可，不必真的引爆，也可再按一次 `ni` 看爆炸提示）。
2. **第二轮（正确输入）**：执行 `run answers.txt`（确认 `answers.txt` 第一行是第一关正确字符串）。同样停在 `phase_1`，先在入口执行 `x/gx $rsp` 记下返回地址；再单步到 `test eax, eax` 之后，查看 `print $eax`、`info registers eflags`；继续 `ni` 走过 `je`、`add rsp, 0x8`，停在 `ret`（`0x400efb`）前再次执行 `x/gx $rsp`，确认栈顶恢复为 `0x400e3f`。

截取包含第二轮 `print $eax`、`info registers eflags`、`je` 跳到 `0x400ef7` 以及 `ret` 前 `x/gx $rsp` 结果的 GDB 终端画面，保存为 `imgs/lab11_phase1.png`。

![phase_1 双路径复盘与 ret 前栈顶确认](imgs/lab11_phase1.png)

根据本人两轮观察填写下表并回答 3 个简短问题：

| 调试轮次 | `x/s $rdi` 读到的内容 | `strings_not_equal` 返回的 `eax` | `test eax, eax` 后的 `ZF` | 执行 `je` 后的 `$rip` |
| :--- | :--- | :--- | :--- | :--- |
| 第一轮（本人学号） | `"2026010022"` | `1` | `0`（未置位，`eflags` 里没有 `ZF`） | `0x400ef2 <phase_1+18>`（`call explode_bomb`） |
| 第二轮（`answers.txt`） | `"Border relations with Canada have never been better."` | `0` | `1`（已置位，`eflags` 里出现 `ZF`） | `0x400ef7 <phase_1+23>`（跳过 `explode_bomb`） |

1. 为什么 `strings_not_equal` 返回 `0` 时，`je` 反而会跳过去避开 `explode_bomb`？结合 `test eax, eax` 与 `ZF` 说明。

   > 本人解释：`strings_not_equal` 返回 `0` 表示两个字符串相等，因为它的语义是“不相等就返回 1、相等就返回 0”。紧跟着的 `test eax, eax` 是把 `eax` 和它自己做按位与（`eax & eax`），只根据结果是否为零设置零标志 `ZF`，不改变 `eax` 的值：`eax = 0` 时结果为 `0`，于是 `ZF = 1`；而 `je` 的条件正是“零标志为 1 就跳”，所以 `ZF = 1` 时 `je` 跳转到 `0x400ef7 <phase_1+23>`，直接把 `call explode_bomb` 那一条指令跨过去，再执行 `add rsp,0x8; ret` 回到 `main+159`。反过来，如果两串不相等，`strings_not_equal` 返回 `1`，`test` 得到非零结果，`ZF = 0`，`je` 不跳，`rip` 顺序落到 `<+18>` 的 `call explode_bomb` 就引爆了。所以“返回 0 反而跳过去”并不矛盾：`je` 判断的是“结果为零”，而这里恰好用“返回 0”表示“相等”。

2. 第二轮中，在 `phase_1` 入口和 `ret` 之前两次执行 `x/gx $rsp` 读到的 8 字节地址是什么？它在 `main` 里对应哪一条指令？如果把 `add rsp, 0x8` 删掉直接执行 `ret`，会发生什么问题？

   > 本人解释：两次读到的都是 `0x0000000000400e3f`，小端字节是 `3f 0e 40 00 00 00 00 00`。这个地址对应 `main` 里的 `<main+159>`，也就是 `call 0x4015c4 <phase_defused>` 那一条指令——它是 `main+154` 执行 `call phase_1` 时由 `call` 自动压进栈的返回地址，`phase_1` 靠 `ret` 从栈顶取回它才能回到 `main`。入口时 `rsp` 正指着它；中间 `<+0>` 的 `sub rsp,0x8` 把 `rsp` 往下挪了 8 字节去凑 16 字节对齐，所以 `ret` 之前必须用 `<+23>` 的 `add rsp,0x8` 把 `rsp` 加回来，才能重新对准这 8 字节。如果把 `add rsp, 0x8` 删掉直接 `ret`，`ret` 会从对齐空槽里取出 8 字节垃圾数据当作返回地址装进 `rip`，程序跳到这个非法地址，通常立刻 `Segmentation fault` 崩溃，回不到 `main+159`，也就不会打印第一关的过关提示。

3. 在任务 2 中，为什么 `fgets(line, sizeof(line), fp)` 必须传入缓冲区大小 `sizeof(line)`，并且读取后常常需要去掉末尾的 `'\n'`？

   > 本人解释：第二个参数 `sizeof(line)` 是告诉 `fgets` 这个缓冲区一共有多少字节，它最多只读入 `sizeof(line) - 1` 个字符，剩下的一个位置留给字符串结尾符 `'\0'` 自动补上。这样即使文件里某一行特别长，也不会写超过 `line` 的边界去覆盖别的变量或栈上的返回地址——`scanf` 里写 `%15s` 加宽度限制是同一个道理。而去掉末尾换行符，是因为 `fgets` 的行读语义是“一直读到换行符为止，并且把换行符也存进缓冲区”，所以文件里写 `ID-2026010022`，`line` 里实际存的是 `I D - 2 0 2 6 0 1 0 0 2 2` 再加上一个 `'\n'` 和结尾的 `'\0'`。如果直接拿它和程序里的 `expected` 做 `strcmp`，会因为这个多出来的 `'\n'` 判定不相等，本该 `PASS` 的变成 `WRONG`。所以要先求长度，判断最后一个字符是不是换行符，是就改成 `'\0'`，把字符串真正截断在内容末尾再比较。

## 四、文件提交与截止时间

将填写完成的报告和三张本人截图按以下结构放入课程仓库。`bomb`、`bomb.c`、`answers.txt`、`.c`/可执行文件及 `secret.txt` 均留在本地环境，无需提交到个人目录。

```text
学号姓名/
└── Lab11/
    ├── Lab11.md
    └── imgs/
        ├── lab11_scanf.png
        ├── lab11_file.png
        └── lab11_phase1.png
```

提交前逐项核对：

- `Lab11.md` 填写姓名、10 位学号、任务 1 与任务 2 的 C 源码、任务 3 的双路径记录表和 3 道简答题。
- `lab11_scanf.png` 显示 `scanf_task.c` 编译及正确输入（含本人学号）、错误输入两次运行结果。
- `lab11_file.png` 显示 `file_task.c` 编译及 `PASS`、`WRONG`、文件打不开三种情况的运行结果。
- `lab11_phase1.png` 显示第二轮在 GDB 中观察到的 `eax`、`eflags`、`je` 跳转目标以及 `ret` 前 `x/gx $rsp` 的结果。
- 三张截图为 PNG 格式，Markdown 预览中清晰可见，每张不超过 5 MB。提交范围为目录树中的 4 个文件。

PR 标题为 `[学号姓名]Lab11作业提交`，右方括号后不留空格；一个 PR 只包含本人的本次 Lab11 文件。

**截止时间：2026 年 12 月 11 日 24:00（即 2026 年 12 月 12 日 00:00，北京时间）。**

以 GitHub 记录的最后一次向 PR 推送的时间为准。截止之后新建 PR 或继续推送修改均按超时处理。
