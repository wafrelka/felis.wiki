## 略記
|記法|説明|
|---|---|
|Rd|destination 汎用レジスタ|
|Rs, Rt|source 汎用レジスタ|
|Fd|destination FPUレジスタ|
|Fs, Ft|source FPUレジスタ|
|Ra|R31|
|PC|プログラムカウンタ (下位2ビットは常に0)|
|ConstX|X-bit 即値|
|X[x:y]|X のうち下位 x ～ y ビット|
|Mem32[V]|アドレス V から 32 ビット (V の下位 2 ビットは常に 0 へ強制変換)|
|X_x|X を符号拡張したもの|
|X_u|X を unsigned として解釈したもの|
|X_s|X を signed として解釈したもの|
|X_int|X を int として解釈したもの|
|X_float|X を float として解釈したもの|

## 一般命令
### いろいろ - 4個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|4|NOP|- (J)|NOP|
|5|HALT|- (J)|停止|
|6|IN|Rd, -, - (I)|UART モジュールから 8 bit 受信して Rd[7:0] に格納)|
|7|OUT|-, Rs, -, (I)|UART モジュールに Rs[7:0] を送信|

### 加減算 - 4個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|8|ADD|Rd, Rs, Rt, - (R)|Rd = Rs + Rt|
|9|ADDI|Rd, Rs, Const16 (I)|Rd = Rs + Const16_x|
|10|SUB|Rd, Rs, Rt, - (R)|Rd = Rs - Rt|
|11|LUI|Rd, -, Const16 (I)|Rd = Const16 << 16|

### 乗除算 - 2個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|12|DIV|Rd, Rs, Rt, - (R)|Rd = Rs_s / Rt_s|
|13|MULT|Rd, Rs, Rt, - (R)|Rd = Rs_s * Rt_s|

### ビット演算 - 10個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|16|SLL|Rd, Rs, -, Shift5 (R)|Rd = Rs << Shift5|
|17|SRA|Rd, Rs, -, Shift5 (R)|Rd = Rs_x >> Shift5|
|18|SRL|Rd, Rs, -, Shift5 (R)|Rd = Rs >> Shift5|
|20|AND|Rd, Rs, Rt, - (R)|Rd = Rs AND Rt|
|21|ANDI|Rd, Rs, Const16 (I)|Rd = Rs AND Const16|
|22|OR|Rd, Rs, Rt, - (R)|Rd = Rs OR Rt|
|23|ORI|Rd, Rs, Const16 (I)|Rd = Rs OR Const16|
|24|XOR|Rd, Rs, Rt, - (R)|Rd = Rs XOR Rt|
|25|XORI|Rd, Rs, Const16 (I)|Rd = Rs XOR Const16|
|26|NOR|Rd, Rs, Rt, - (R)|Rd = NOT (Rs OR Rt)|

### メモリ入出力 - 4個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|28|LW|Rd, Rs, Off16 (I)|Rd = Mem32[Rs + Off16_s]|
|29|LWO|Rd, Rs, Rt, - (R)|Rd = Mem32[Rs + Rt]| 
|30|SW|Rs, Rt, Off16 (I)|Mem32[Rt + Off16_s] = Rs|
|31|SWO|Rs, Rt, Ru, - (R)|Mem32[Rt + Ru] = Rs|

### 分岐命令 - 11個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|32|BEQ|Rs, Rt, Off16 (I)|PC += Off16_s * 4 if Rs == Rt|
|33|BGEZ|Rs, -, Off16 (I)|PC += Off18_s * 4 if Rs_s >= 0|
|34|BGTZ|Rs, -, Off16 (I)|PC += Off18_s * 4 if Rs_s > 0|
|35|BLEZ|Rs, -, Off16 (I)|PC += Off18_s * 4 if Rs_s <= 0|
|36|BLTZ|Rs, -, Off16 (I)|PC += Off18_s * 4 if Rs_s < 0|
|37|BGEZAL|Rs, -, Off16 (I)|Ra = PC + 4; PC += Off18_s * 4 if Rs_s >= 0|
|38|BLTZAL|Rs, -, Off16 (I)|Ra = PC + 4; PC += Off18_s * 4 if Rs_s < 0|
|39|J|Addr26 (J)|PC[27:2] = Addr26|
|40|JAL|Addr26 (J)|Ra = PC + 4; PC[27:2] = Addr26|
|41|JR|Rs, -, - (I)|PC = Rs|
|42|JALR|Rd, Rs, - (I)|Rd = PC + 4; PC = Rs| 

## FPU命令

### FPUメモリ入出力 - 6個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|48|LWC1|Fd, Rs, Off16 (I)|Fd = Mem32[Rs + Off16_s]|
|49|LWOC1|Fd, Rs, Rt, - (R)|Fd = Mem32[Rs + Rt]| 
|50|SWC1|Fs, Rd, Off16 (I)|Mem32[Rd + Off16_s] = Fs|
|51|SWOC1|Fs, Rt, Ru, - (R)|Mem32[Rt + Ru] = Fs|
|52|MTC1|Fd, Rs, - (I)|Fd = Rs|
|53|MFC1|Rd, Fs, - (I)|Rd = Fs|

### 浮動小数点演算 - 9個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|54|ABS.S|Fd, Fs, - (I)|Fd = abs(Fs)|
|55|NEG.S|Fd, Fs, - (I)|Fd = -Fs|
|56|ADD.S|Fd, Fs, Ft, - (R)|Fd = Fs + Ft|
|57|SUB.S|Fd, Fs, Ft, - (R)|Fd = Fs - Ft|
|58|MUL.S|Fd, Fs, Ft, - (R)|Fd = Fs * Ft|
|59|DIV.S|Fd, Fs, Ft, - (R)|Fd = Fs / Ft|
|60|CVT.S.W|Fd, Fs, - (I)|Fd = float(Fs_int)|
|61|CVT.W.S|Fd, Fs, - (I)|Fd = int(Fs_float)|
|62|MOV.S|Fd, Fs, - (I)|Fd = Fs|

## 疑似命令
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|x|MOV|Rd, Rs|Rd = Rs|
