## 概要

- インオーダー実行
- パイプラインなし
- 割り込みなし
- 遅延スロットなし
- レジスタ32個
  - 特殊レジスタ1個 (R0)
    - R0: source として用いると常に 0 を返す (destination としては使わない)
  - 汎用レジスタ31個 (R1, R2, ..., R31)
- FPUレジスタ32個
  - 汎用レジスタ32個 (F0, F1, ..., F31)

## 命令セット

### 略記
|記法|説明|
|---|---|
|Rd|destination レジスタ|
|Rs, Rt|source レジスタ|
|Ra|R31|
|Acc|アキュムレータ (ALU 内蔵)|
|Hi, Lo|Hi = Acc[63:32], Lo = Acc[31:0]|
|PC|プログラムカウンタ|
|ConstX|X-bit 即値|
|X[x:y]|X のうち下位 x ～ y ビット|
|MemX[V]|アドレス V から X ビット|
|X_x|X を符号拡張したもの|
|X_u|X を unsigned として解釈したもの|
|X_s|X を signed として解釈したもの|

### 加減算 - 4個
|ニーモニック|引数|説明|
|---|---|---|
|ADD|Rd, Rs, Rt|Rd = Rs + Rt|
|ADDI|Rd, Rs, Const16|Rd = Rs + Const16_x|
|SUB|Rd, Rs, Rt|Rd = Rs - Rt|
|LUI|Rd, Const16|Rd = Const16 << 16|

### ビット演算 - 13個
|ニーモニック|引数|説明|
|---|---|---|
|SLL|Rd, Rs, Shift5|Rd = Rs << Shift5|
|SLLV|Rd, Rs, Rt|Rd = Rs << Rt[4:0]|
|SRA|Rd, Rs, Shift5|Rd = Rs_x >> Shift5|
|SRAV|Rd, Rs, Rt|Rd = Rs_x >> Rt[4:0]|
|SRL|Rd, Rs, Shift5|Rd = Rs >> Shift5|
|SRLV|Rd, Rs, Rt|Rd = Rs >> Rt[4:0]|
|AND|Rd, Rs, Rt|Rd = Rs AND Rt|
|ANDI|Rd, Rs, Const16|Rd = Rs AND Const16|
|OR|Rd, Rs, Rt|Rd = Rs OR Rt|
|ORI|Rd, Rs, Const16|Rd = Rs OR Const16|
|XOR|Rd, Rs, Rt|Rd = Rs XOR Rt|
|XORI|Rd, Rs, Const16|Rd = Rs XOR Const16|
|NOR|Rd, Rs, Rt|Rd = NOT (Rs OR Rt)|

### 乗除算 - 8個
|ニーモニック|引数|説明|
|---|---|---|
|DIV|Rs, Rt|Lo = Rs_s / Rt_s; Hi = Rs_s mod Rt_s|
|DIVU|Rs, Rt|Lo = Rs_u / Rt_u; Hi = Rs_u mod Rt_u|
|MULT|Rs, Rt|Acc = Rs_s * Rt_s|
|MULTU|Rs, Rt|Acc = Rs_u * Rt_u|
|MFHI|Rd|Rd = Hi|
|MFLO|Rd|Rd = Lo|
|MTHI|Rs|Hi = Rs|
|MTLO|Rs|Lo = Rs|

### 分岐命令 - 11個
|ニーモニック|引数|説明|
|---|---|---|
|BEQ|Rs, Rt, Off18|PC += Off18_s if Rs == Rt|
|BGEZ|Rs, Off18|PC += Off18_s if Rs_s >= 0|
|BGTZ|Rs, Off18|PC += Off18_s if Rs_s > 0|
|BLEZ|Rs, Off18|PC += Off18_s if Rs_s <= 0|
|BLTZ|Rs, Off18|PC += Off18_s if Rs_s < 0|
|BGEZAL|Rs, Off18|Ra = PC + 4; PC += Off18_s if Rs_s >= 0|
|BLTZAL|Rs, Off18|Ra = PC + 4; PC += Off18_s if Rs_s < 0|
|J|Addr28|PC[27:0] = Addr28|
|JAL|Addr28|Ra = PC + 4; PC[27:0] = Addr28|
|JR|Rs|PC = Rs|
|JALR|Rd, Rs|Rd = PC + 4; PC = Rs|
※ Off18, Addr28 のうち下位 2bit は 00 で固定なので実際にマシンコードの中で指定するのは残りの部分だけ

### メモリ入出力 - 5個
|ニーモニック|引数|説明|
|---|---|---|
|LB|Rd, Rs, Off16|Rd = Mem8[Rs + Off16_s]_x|
|LBU|Rd, Rs, Off16|Rd = Mem8[Rs + Off16_s]|
|LW|Rd, Rs, Off16|Rd = Mem32[Rs + Off16_s]|
|SB|Rs, Rt, Off16|Mem8[Rt + Off16_s] = Rs|
|SW|Rs, Rt, Off16|Mem32[Rt + Off16_s] = Rs|
