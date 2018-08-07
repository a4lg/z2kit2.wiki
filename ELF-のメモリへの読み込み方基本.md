ELF ファイルのヘッダに直接入っているポインタは (主に) 次の二種類。
* プログラムヘッダ (program headers)
* セクションヘッダ (section headers)

# セクションヘッダ

(典型的な ELF ファイルでは) `.text` セクションにプログラムの内容、`.data` に読み書きするデータ、`.bss` にゼロ初期化されるデータのように、その種類に応じて複数の “セクション” を持つ。これらのセクションに関する情報は、`readelf` コマンドに `-S` オプションを付けることで読み取ることができる。

x86_64 用の Hello World (C 言語実装) を与えた例 (`readelf -S hello1`):

```
There are 27 section headers, starting at offset 0x1128:

Section Headers:
  [Nr] Name              Type             Address           Offset
       Size              EntSize          Flags  Link  Info  Align
  [ 0]                   NULL             0000000000000000  00000000
       0000000000000000  0000000000000000           0     0     0
  [ 1] .interp           PROGBITS         0000000000000238  00000238
       000000000000001c  0000000000000000   A       0     0     1
  [ 2] .note.ABI-tag     NOTE             0000000000000254  00000254
       0000000000000020  0000000000000000   A       0     0     4
  [ 3] .note.gnu.build-i NOTE             0000000000000274  00000274
       0000000000000024  0000000000000000   A       0     0     4
  [ 4] .gnu.hash         GNU_HASH         0000000000000298  00000298
       000000000000001c  0000000000000000   A       5     0     8
  [ 5] .dynsym           DYNSYM           00000000000002b8  000002b8
       00000000000000a8  0000000000000018   A       6     1     8
  [ 6] .dynstr           STRTAB           0000000000000360  00000360
       0000000000000082  0000000000000000   A       0     0     1
  [ 7] .gnu.version      VERSYM           00000000000003e2  000003e2
       000000000000000e  0000000000000002   A       5     0     2
  [ 8] .gnu.version_r    VERNEED          00000000000003f0  000003f0
       0000000000000020  0000000000000000   A       6     1     8
  [ 9] .rela.dyn         RELA             0000000000000410  00000410
       00000000000000c0  0000000000000018   A       5     0     8
  [10] .rela.plt         RELA             00000000000004d0  000004d0
       0000000000000018  0000000000000018  AI       5    22     8
  [11] .init             PROGBITS         00000000000004e8  000004e8
       0000000000000017  0000000000000000  AX       0     0     4
  [12] .plt              PROGBITS         0000000000000500  00000500
       0000000000000020  0000000000000010  AX       0     0     16
  [13] .plt.got          PROGBITS         0000000000000520  00000520
       0000000000000008  0000000000000008  AX       0     0     8
  [14] .text             PROGBITS         0000000000000530  00000530
       00000000000001a2  0000000000000000  AX       0     0     16
  [15] .fini             PROGBITS         00000000000006d4  000006d4
       0000000000000009  0000000000000000  AX       0     0     4
  [16] .rodata           PROGBITS         00000000000006e0  000006e0
       0000000000000012  0000000000000000   A       0     0     4
  [17] .eh_frame_hdr     PROGBITS         00000000000006f4  000006f4
       000000000000003c  0000000000000000   A       0     0     4
  [18] .eh_frame         PROGBITS         0000000000000730  00000730
       0000000000000100  0000000000000000   A       0     0     8
  [19] .init_array       INIT_ARRAY       0000000000200db8  00000db8
       0000000000000008  0000000000000008  WA       0     0     8
  [20] .fini_array       FINI_ARRAY       0000000000200dc0  00000dc0
       0000000000000008  0000000000000008  WA       0     0     8
  [21] .dynamic          DYNAMIC          0000000000200dc8  00000dc8
       00000000000001f0  0000000000000010  WA       6     0     8
  [22] .got              PROGBITS         0000000000200fb8  00000fb8
       0000000000000048  0000000000000008  WA       0     0     8
  [23] .data             PROGBITS         0000000000201000  00001000
       0000000000000010  0000000000000000  WA       0     0     8
  [24] .bss              NOBITS           0000000000201020  00001010
       0000000000001020  0000000000000000  WA       0     0     32
  [25] .comment          PROGBITS         0000000000000000  00001010
       0000000000000024  0000000000000001  MS       0     0     1
  [26] .shstrtab         STRTAB           0000000000000000  00001034
       00000000000000ee  0000000000000000           0     0     1
Key to Flags:
  W (write), A (alloc), X (execute), M (merge), S (strings), I (info),
  L (link order), O (extra OS processing required), G (group), T (TLS),
  C (compressed), x (unknown), o (OS specific), E (exclude),
  l (large), p (processor specific)
```

しかし、基本的にはこれは普通のプログラムをロードする際には用いられない。
セクションヘッダというものは基本的に **プログラムを構成する複数のオブジェクトファイルをリンクする** ときに使われることを主に想定しているからだ。

## 例外 (読み飛ばし OK)

とはいえ例外もある。例えば Linux 用のカーネルモジュール (`*.ko`; Loadable Kernel Module) がそれだ。これは実行形式としてリンクする前のオブジェクトファイルフォーマットとして入っていて、後述のプログラムヘッダを持たない。Linux カーネルはセクションヘッダを直接読んで (例えば `A` フラグの付いているセクションをメモリにロードするなどして) カーネルモジュールをロードする。

次の例はとある Linux 用ルートキット (rootkit) を `readelf` に与えた例である (`readelf -h -l -S rootkit`):

```
ELF Header:
  Magic:   7f 45 4c 46 01 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF32
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              REL (Relocatable file)
  Machine:                           Intel 80386
  Version:                           0x1
  Entry point address:               0x0
  Start of program headers:          0 (bytes into file)
  Start of section headers:          8512 (bytes into file)
  Flags:                             0x0
  Size of this header:               52 (bytes)
  Size of program headers:           0 (bytes)
  Number of program headers:         0
  Size of section headers:           40 (bytes)
  Number of section headers:         19
  Section header string table index: 16

Section Headers:
  [Nr] Name              Type            Addr     Off    Size   ES Flg Lk Inf Al
  [ 0]                   NULL            00000000 000000 000000 00      0   0  0
  [ 1] .text             PROGBITS        00000000 000034 001b08 00  AX  0   0  4
  [ 2] .rel.text         REL             00000000 002ef4 0007a0 08     17   1  4
  [ 3] .data             PROGBITS        00000000 001b3c 000038 00  WA  0   0  4
  [ 4] .rel.data         REL             00000000 003694 000050 08     17   3  4
  [ 5] .bss              NOBITS          00000000 001b74 000000 00  WA  0   0  4
  [ 6] .note             NOTE            00000000 001b74 000014 00      0   0  1
  [ 7] .modinfo          PROGBITS        00000000 001b88 00002a 00   A  0   0  1
  [ 8] .rodata.str1.32   PROGBITS        00000000 001bc0 000100 01 AMS  0   0 32
  [ 9] .rodata.str1.1    PROGBITS        00000000 001cc0 000052 01 AMS  0   0  1
  [10] .fixup            PROGBITS        00000000 001d12 000180 00  AX  0   0  1
  [11] .rel.fixup        REL             00000000 0036e4 000108 08     17  10  4
  [12] __ex_table        PROGBITS        00000000 001e94 0001c8 00   A  0   0  4
  [13] .rel__ex_table    REL             00000000 0037ec 000390 08     17  12  4
  [14] __ksymtab         PROGBITS        00000000 00205c 000000 00      0   0  1
  [15] .comment          PROGBITS        00000000 00205c 000036 00      0   0  1
  [16] .shstrtab         STRTAB          00000000 002092 0000ad 00      0   0  1
  [17] .symtab           SYMTAB          00000000 002438 000660 10     18  31  4
  [18] .strtab           STRTAB          00000000 002a98 000459 00      0   0  1
Key to Flags:
  W (write), A (alloc), X (execute), M (merge), S (strings), I (info),
  L (link order), O (extra OS processing required), G (group), T (TLS),
  C (compressed), x (unknown), o (OS specific), E (exclude),
  p (processor specific)

There are no program headers in this file.
```

# プログラムヘッダ

実際にプログラムの読み込まれ方を知る上で最重要なのが、プログラムヘッダである。これは `readelf` コマンドに `-l` オプションを与えることで情報をダンプすることができる (`readelf -l hello1`):

```

Elf file type is DYN (Shared object file)
Entry point 0x530
There are 9 program headers, starting at offset 64

Program Headers:
  Type           Offset             VirtAddr           PhysAddr
                 FileSiz            MemSiz              Flags  Align
  PHDR           0x0000000000000040 0x0000000000000040 0x0000000000000040
                 0x00000000000001f8 0x00000000000001f8  R      0x8
  INTERP         0x0000000000000238 0x0000000000000238 0x0000000000000238
                 0x000000000000001c 0x000000000000001c  R      0x1
      [Requesting program interpreter: /lib64/ld-linux-x86-64.so.2]
  LOAD           0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000830 0x0000000000000830  R E    0x200000
  LOAD           0x0000000000000db8 0x0000000000200db8 0x0000000000200db8
                 0x0000000000000258 0x0000000000001288  RW     0x200000
  DYNAMIC        0x0000000000000dc8 0x0000000000200dc8 0x0000000000200dc8
                 0x00000000000001f0 0x00000000000001f0  RW     0x8
  NOTE           0x0000000000000254 0x0000000000000254 0x0000000000000254
                 0x0000000000000044 0x0000000000000044  R      0x4
  GNU_EH_FRAME   0x00000000000006f4 0x00000000000006f4 0x00000000000006f4
                 0x000000000000003c 0x000000000000003c  R      0x4
  GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000000 0x0000000000000000  RW     0x10
  GNU_RELRO      0x0000000000000db8 0x0000000000200db8 0x0000000000200db8
                 0x0000000000000248 0x0000000000000248  R      0x1

 Section to Segment mapping:
  Segment Sections...
   00
   01     .interp
   02     .interp .note.ABI-tag .note.gnu.build-id .gnu.hash .dynsym .dynstr .gnu.version .gnu.version_r .rela.dyn .rela.plt .init .plt .plt.got .text .fini .rodata .eh_frame_hdr .eh_frame
   03     .init_array .fini_array .dynamic .got .data .bss
   04     .dynamic
   05     .note.ABI-tag .note.gnu.build-id
   06     .eh_frame_hdr
   07
   08     .init_array .fini_array .dynamic .got
```

ここで最重要なのが、`LOAD` というタイプ (`PT_LOAD`) を持つプログラムヘッダだ。これは ELF ファイルの内容をメモリ上のどこに配置するかを直接決める重要な役割を持っている。そのほかにも、動的なプログラムのロードに必要な情報がいろいろ入っている――が、まずは `LOAD` プログラムヘッダをちゃんと見てみよう。

## `LOAD` プログラムヘッダ

```
  Type           Offset             VirtAddr           PhysAddr
                 FileSiz            MemSiz              Flags  Align
  LOAD           0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000830 0x0000000000000830  R E    0x200000
  LOAD           0x0000000000000db8 0x0000000000200db8 0x0000000000200db8
                 0x0000000000000258 0x0000000000001288  RW     0x200000
```

読みやすさのために、少し変形してみよう。

```
Type Offset     VirtAddr   PhysAddr   FileSiz    MemSiz      Flags  Align
LOAD 0x00000000 0x00000000 0x00000000 0x00000830 0x00000830  R E    0x200000
LOAD 0x00000db8 0x00200db8 0x00200db8 0x00000258 0x00001288  RW     0x200000
```

`hello1` プログラムが今風の PIE (位置独立実行形式; Position Independent Executable) になっているため直観的ではないところもあるが、`LOAD` プログラムヘッダが指示していることは単純明快。

> ELF ファイルの先頭から Offset バイト先を先頭とする FileSiz バイトのデータを、仮想アドレス VirtAddr (もしくは物理アドレス PhysAddr) を先頭とする MemSiz バイトのメモリ領域にマッピングする。

つまり最初の `LOAD` プログラムヘッダは、ELF のファイル先頭 (オフセット 0) から 0x830 バイトを、仮想アドレス 0 からの 0x830 バイトにマッピングするということを意味する。仮想アドレス 0 (見た目上 NULL アドレス) にマッピングしているというのが直観的ではないが、これは実際にロードされるときに適宜再配置される。実際には、ロードすると決められたある位置を先頭として、その先頭自体 (VirtAddr 0) にマッピングするということになる。

ふたつめの `LOAD` プログラムヘッダでは FileSiz と MemSiz が大きく異なっている (実は、これを説明するためにダミーのデータ領域を Hello World プログラムに持たせている) が、これは問題ない。FileSiz より MemSiz の方が大きいとき、ファイルから読み込まれなかった領域はゼロで初期化される。`.bss` (ゼロ初期化セクション) のようなものはファイル内にその容量を持たせておくだけ無駄なので、敢えて FileSiz を小さくして実行時に必要な量 (MemSiz - FileSiz) のゼロ初期化メモリを確保させるという方法が用いられる。

この原則がわかれば、ELF ファイルを自分でロードして実行時のメモリレイアウトを得ることができる。

## `GNU_STACK` プログラムヘッダ (読み飛ばし OK)

プログラムヘッダの中には、メモリアドレスを示さないものがある。`PT_GNU_STACK` (0x6474e551) を持つものがその一例である。

`GNU_STACK` プログラムヘッダは、スタック領域に割り当てるべきアクセス制限を指定する。ここで重要なのはフラグ (`LOAD` プログラムヘッダの場合、読み込まれるメモリのアクセス制限を指定する) で、セキュリティ設定が有効な状態でコンパイルされると、`RW` のように実行権限 (`X`) を含まないようになる。これは、スタック領域を実行不可能にするということを意味しており、スタック領域に実行コードを配置する攻撃を実行不可能にする。逆に `RWX` が付けられている場合だと、大抵の場合は**意図的に** (例えば互換性などの理由で?) スタックを実行可能にしていることを意味する (古いプログラムのバイナリだとこのプログラムヘッダ自体付いていない)。

## `INTERP` プログラムヘッダ (読み飛ばし OK)

`INTERP` プログラムヘッダ (interpreter の略) は、動的に (共有ライブラリと) リンクされる実行形式にとって必要不可欠なものである。指定されたアドレスには実行パス (上記の場合 `/lib64/ld-linux-x86-64.so.2`) が書かれており、Linux カーネルの場合はこのプログラムヘッダを読み込み、実行ファイルとここで指定される動的リンカーを読み込んだ上で**動的リンカーの方を**実行する。動的リンカーは自身の初期化や実行ファイルの再配置や (libc を含む) 共有ライブラリ等の読み込みを行った後で制御をメインの実行ファイルに移す。

ポイントは、複雑な仕組みを有する共有ライブラリの読み込みや再配置などはカーネルが行うのではなく、ユーザーモードで (カーネルの与えた最小限の情報に基づいて) 動作する動的リンカーが行う、ということだ。

## 課題: `LOAD` プログラムヘッダ

`elffile.py` にある `ELFFile` クラスに、与えられた仮想メモリアドレスと長さから、そこに読み込まれるべきデータを返すメソッド `read_by_vaddr` を実装してみよう (master ブランチにはテンプレートだけ入れてある)。ただし、読み込まれていない部分のデータはゼロ埋めすること。同クラスの `program_loadinfo` には `LOAD` プログラムヘッダ (`Elf32_Phdr` もしくは `Elf64_Phdr`) のリスト (存在する場合) が入るようになっているので、それを使ってみよう。

| readelf 名 | ELF 構造体メンバー名 |
| ---------- | -------------------- |
| Offset     | p_offset             |
| VirtAddr   | p_vaddr              |
| FileSiz    | p_filesz             |
| MemSiz     | p_memsz              |