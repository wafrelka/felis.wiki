## 略記
|記法|説明|
|---|---|
|Rd|destination 汎用レジスタ|
|Rs, Rt|source 汎用レジスタ|
|Fd|destination FPUレジスタ|
|Fs, Ft|source FPUレジスタ|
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
|X_int|X を int として解釈したもの|
|X_float|X を float として解釈したもの|

## 一般命令
### なんか
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|0|NOP||NOP|
|60|HALT||停止|

### 加減算 - 4個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|1|ADD|Rd, Rs, Rt|Rd = Rs + Rt|
|2|ADDI|Rd, Rs, Const16|Rd = Rs + Const16_x|
|3|SUB|Rd, Rs, Rt|Rd = Rs - Rt|
|4|LUI|Rd, Const16|Rd = Const16 << 16|

### ビット演算 - 13個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|5|SLL|Rd, Rs, Shift5|Rd = Rs << Shift5|
|6|SLLV|Rd, Rs, Rt|Rd = Rs << Rt[4:0]|
|7|SRA|Rd, Rs, Shift5|Rd = Rs_x >> Shift5|
|8|SRAV|Rd, Rs, Rt|Rd = Rs_x >> Rt[4:0]|
|9|SRL|Rd, Rs, Shift5|Rd = Rs >> Shift5|
|10|SRLV|Rd, Rs, Rt|Rd = Rs >> Rt[4:0]|
|11|AND|Rd, Rs, Rt|Rd = Rs AND Rt|
|12|ANDI|Rd, Rs, Const16|Rd = Rs AND Const16|
|13|OR|Rd, Rs, Rt|Rd = Rs OR Rt|
|14|ORI|Rd, Rs, Const16|Rd = Rs OR Const16|
|15|XOR|Rd, Rs, Rt|Rd = Rs XOR Rt|
|16|XORI|Rd, Rs, Const16|Rd = Rs XOR Const16|
|17|NOR|Rd, Rs, Rt|Rd = NOT (Rs OR Rt)|

### 乗除算 - 8個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|18|DIV|Rs, Rt|Lo = Rs_s / Rt_s; Hi = Rs_s mod Rt_s|
|19|DIVU|Rs, Rt|Lo = Rs_u / Rt_u; Hi = Rs_u mod Rt_u|
|20|MULT|Rs, Rt|Acc = Rs_s * Rt_s|
|21|MULTU|Rs, Rt|Acc = Rs_u * Rt_u|
|22|MFHI|Rd|Rd = Hi|
|23|MFLO|Rd|Rd = Lo|
|24|MTHI|Rs|Hi = Rs|
|25|MTLO|Rs|Lo = Rs|

### 分岐命令 - 11個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|26|BEQ|Rs, Rt, Off18|PC += Off18_s if Rs == Rt|
|27|BGEZ|Rs, Off18|PC += Off18_s if Rs_s >= 0|
|28|BGTZ|Rs, Off18|PC += Off18_s if Rs_s > 0|
|29|BLEZ|Rs, Off18|PC += Off18_s if Rs_s <= 0|
|30|BLTZ|Rs, Off18|PC += Off18_s if Rs_s < 0|
|31|BGEZAL|Rs, Off18|Ra = PC + 4; PC += Off18_s if Rs_s >= 0|
|32|BLTZAL|Rs, Off18|Ra = PC + 4; PC += Off18_s if Rs_s < 0|
|33|J|Addr28|PC[27:0] = Addr28|
|34|JAL|Addr28|Ra = PC + 4; PC[27:0] = Addr28|
|35|JR|Rs|PC = Rs|
|36|JALR|Rd, Rs|Rd = PC + 4; PC = Rs|
※ Off18, Addr28 のうち下位 2bit は 00 で固定なので実際にマシンコードの中で指定するのは残りの部分だけ

### メモリ入出力 - 5個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|37|LB|Rd, Rs, Off16|Rd = Mem8[Rs + Off16_s]_x|
|38|LBU|Rd, Rs, Off16|Rd = Mem8[Rs + Off16_s]|
|39|LW|Rd, Rs, Off16|Rd = Mem32[Rs + Off16_s]|
|40|SB|Rs, Rt, Off16|Mem8[Rt + Off16_s] = Rs|
|41|SW|Rs, Rt, Off16|Mem32[Rt + Off16_s] = Rs|

## FPU命令

### 浮動小数点演算 - 9個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|42|ABS.S|Fd, Fs|Fd = abs(Fs)|
|43|NEG.S|Fd, Fs|Fd = -Fs|
|44|ADD.S|Fd, Fs, Ft|Fd = Fs + Ft|
|45|SUB.S|Fd, Fs, Ft|Fd = Fs - Ft|
|46|MUL.S|Fd, Fs, Ft|Fd = Fs * Ft|
|47|DIV.S|Fd, Fs, Ft|Fd = Fs / Ft|
|48|CVT.S.W|Fd, Fs|Fd = float(Fs_int)|
|49|CVT.W.S|Fd, Fs|Fd = int(Fs_float)|
|50|MOV.S|Fd, Fs|Fd = Fs|

### FPU分岐命令 - 5個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|51|C.EQ.S|Fd, Fs|C1 = (Fd == Fs ? 1 : 0)|
|52|C.LE.S|Fd, Fs|C1 = (Fd <= Fs ? 1 : 0)|
|53|C.LT.S|Fd, Fs|C1 = (Fd < Fs ? 1 : 0)|
|54|BC1T|Addr28|PC = Addr28 if C1 == 1|
|55|BC1F|Addr28|PC = Addr28 if C1 == 0|

### FPUメモリ入出力 - 4個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|56|LWC1|Fd, Rs, Off16|Fd = Mem32[Rs + Off16_s]|
|57|SWC1|Fd, Rs, Off16|Mem32[Rs + Off16_s] = Fd|
|58|MTC1|Fd, Rs|Fd = Rs|
|59|MFC1|Rd, Fs|Rd = Fs|
