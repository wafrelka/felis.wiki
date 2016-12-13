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
|0|NOP|- (J)|NOP|
|1|HALT|- (J)|停止|
|2|IN|Rd, -, - (I)|UART モジュールから 8 bit 受信して Rd[7:0] に格納)|
|3|OUT|Rs, -, -, (I)|UART モジュールに Rs[7:0] を送信|

### 加減算 - 4個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|4|ADD|Rd, Rs, Rt, - (R)|Rd = Rs + Rt|
|5|ADDI|Rd, Rs, Const16 (I)|Rd = Rs + Const16_x|
|6|SUB|Rd, Rs, Rt, - (R)|Rd = Rs - Rt|
|7|LUI|Rd, -, Const16 (I)|Rd = Const16 << 16|

### 乗除算 - 2個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|8|DIV|Rd, Rs, Rt, - (R)|Rd = Rs_s / Rt_s|
|9|MULT|Rd, Rs, Rt, - (R)|Rd = Rs_s * Rt_s|

### ビット演算 - 10個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|16|SLL|Rd, Rs, -, Shift5 (R)|Rd = Rs << Shift5|
|17|SRA|Rd, Rs, -, Shift5 (R)|Rd = Rs_x >> Shift5|
|18|SRL|Rd, Rs, -, Shift5 (R)|Rd = Rs >> Shift5|
|19|AND|Rd, Rs, Rt, - (R)|Rd = Rs AND Rt|
|20|ANDI|Rd, Rs, Const16 (I)|Rd = Rs AND Const16|
|21|OR|Rd, Rs, Rt, - (R)|Rd = Rs OR Rt|
|22|ORI|Rd, Rs, Const16 (I)|Rd = Rs OR Const16|
|23|XOR|Rd, Rs, Rt, - (R)|Rd = Rs XOR Rt|
|24|XORI|Rd, Rs, Const16 (I)|Rd = Rs XOR Const16|
|25|NOR|Rd, Rs, Rt, - (R)|Rd = NOT (Rs OR Rt)|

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

### 浮動小数点演算 - 9個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|48|ABS.S|Fd, Fs, - (I)|Fd = abs(Fs)|
|49|NEG.S|Fd, Fs, - (I)|Fd = -Fs|
|50|ADD.S|Fd, Fs, Ft, - (R)|Fd = Fs + Ft|
|51|SUB.S|Fd, Fs, Ft, - (R)|Fd = Fs - Ft|
|52|MUL.S|Fd, Fs, Ft, - (R)|Fd = Fs * Ft|
|53|DIV.S|Fd, Fs, Ft, - (R)|Fd = Fs / Ft|
|54|CVT.S.W|Fd, Fs, - (I)|Fd = float(Fs_int)|
|55|CVT.W.S|Fd, Fs, - (I)|Fd = int(Fs_float)|
|56|MOV.S|Fd, Fs, - (I)|Fd = Fs|

### FPUメモリ入出力 - 4個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|60|LWC1|Fd, Rs, Off16 (I)|Fd = Mem32[Rs + Off16_s]|
|61|SWC1|Fd, Rs, Off16 (I)|Mem32[Rs + Off16_s] = Fd|
|62|MTC1|Fd, Rs, - (I)|Fd = Rs|
|63|MFC1|Rd, Fs, - (I)|Rd = Fs|

## 疑似命令
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|x|MOV|Rd, Rs|Rd = Rs|
