## 略記
|記法|説明|
|---|---|
|Rx (Rs, Rt, Rd)|汎用レジスタ|
|Fx (Fs, Ft, Fd)|FPUレジスタ|
|Ra|R31|
|PC|プログラムカウンタ (下位2ビットは常に0)|
|ConstX|X-bit 即値|
|X[x:y]|X のうち下位 x ~ y ビット|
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
|6|IN|-, -, Rd (R)|UART モジュールから 8 bit 受信して Rd[7:0] に格納)|
|7|OUT|Rs, -, -, (R)|UART モジュールに Rs[7:0] を送信|

### 加減算 - 4個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|8|ADD|Rs, Rt, Rd, - (R)|Rd = Rs + Rt|
|9|ADDI|Rs, Rt, Const16 (I)|Rt = Rs + Const16_x|
|10|SUB|Rs, Rt, Rd, - (R)|Rd = Rs - Rt|
|11|LUI|-, Rt, Const16 (I)|Rt = Const16 << 16|

### 乗除算 - 2個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|12|DIV|Rs, Rt, Rd, - (R)|Rd = Rs_s / Rt_s|
|13|MULT|Rs, Rt, Rd, - (R)|Rd = Rs_s * Rt_s|
|14|DIVI|Rs, Rt, Const16 (I)|Rt = Rs_s / Const16_s|
|15|MULTI|Rs, Rt, Const16 (I)|Rt = Rs_s * Const16_s|

### ビット演算 - 10個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|16|SLL|Rs, -, Rd, Shift5 (R)|Rd = Rs << Shift5|
|17|SRA|Rs, -, Rd, Shift5 (R)|Rd = Rs_x >> Shift5|
|18|SRL|Rs, -, Rd, Shift5 (R)|Rd = Rs >> Shift5|
|20|AND|Rs, Rt, Rd, - (R)|Rd = Rs AND Rt|
|21|ANDI|Rs, Rt, Const16 (I)|Rt = Rs AND Const16|
|22|OR|Rs, Rt, Rd, - (R)|Rd = Rs OR Rt|
|23|ORI|Rs, Rt, Const16 (I)|Rt = Rs OR Const16|
|24|XOR|Rs, Rt, Rd, - (R)|Rd = Rs XOR Rt|
|25|XORI|Rs, Rt, Const16 (I)|Rt = Rs XOR Const16|
|26|NOR|Rs, Rt, Rd, - (R)|Rd = NOT (Rs OR Rt)|

### メモリ入出力 - 4個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|28|LW|Rs, Rt, Off16 (I)|Rt = Mem32[Rs + Off16_s]|
|29|LWO|Rs, Rt, Rd, - (R)|Rd = Mem32[Rs + Rt]|
|30|SW|Rs, Rt, Off16 (I)|Mem32[Rt + Off16_s] = Rs|
|31|SWO|Rs, Rt, Rd, - (R)|Mem32[Rt + Rd] = Rs|

### 分岐命令 - 11個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|32|BEQ|Rs, Rt, Off16 (I)|PC += Off16_s * 4 if Rs == Rt|
|33|BGEZ|Rs, -, Off16 (I)|PC += Off16_s * 4 if Rs_s >= 0|
|34|BGTZ|Rs, -, Off16 (I)|PC += Off16_s * 4 if Rs_s > 0|
|35|BLEZ|Rs, -, Off16 (I)|PC += Off16_s * 4 if Rs_s <= 0|
|36|BLTZ|Rs, -, Off16 (I)|PC += Off16_s * 4 if Rs_s < 0|
|37|BGEZAL|Rs, -, Off16 (I)|Ra = PC + 4; PC += Off16_s * 4 if Rs_s >= 0|
|38|BLTZAL|Rs, -, Off16 (I)|Ra = PC + 4; PC += Off16_s * 4 if Rs_s < 0|
|39|J|Addr26 (J)|PC[27:2] = Addr26|
|40|JAL|Addr26 (J)|Ra = PC + 4; PC[27:2] = Addr26|
|41|JR|Rs, -, - (I)|PC = Rs|
|42|JALR|Rs, Rt, - (I)|Rt = PC + 4; PC = Rs|

## FPU命令

### FPUメモリ入出力 - 6個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|48|LWC1|Rs, Ft, Off16 (I)|Ft = Mem32[Rs + Off16_s]|
|49|LWOC1|Rs, Rt, Fd, - (R)|Fd = Mem32[Rs + Rt]|
|50|SWC1|Fs, Rt, Off16 (I)|Mem32[Rt + Off16_s] = Fs|
|51|SWOC1|Fs, Rt, Rd, - (R)|Mem32[Rt + Rd] = Fs|
|52|MTC1|Rs, Ft, - (I)|Ft = Rs|
|53|MFC1|Fs, Rt, - (I)|Rt = Fs|

### 浮動小数点演算 - 9個
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|54|ABS.S|Fs, Ft, - (I)|Ft = abs(Fs)|
|55|NEG.S|Fs, Ft, - (I)|Ft = -Fs|
|56|ADD.S|Fs, Ft, Fd, - (R)|Fd = Fs + Ft|
|57|SUB.S|Fs, Ft, Fd, - (R)|Fd = Fs - Ft|
|58|MUL.S|Fs, Ft, Fd, - (R)|Fd = Fs * Ft|
|59|DIV.S|Fs, Ft, Fd, - (R)|Fd = Fs / Ft|
|60|CVT.S.W|Fs, Ft, - (I)|Ft = float(Fs_int) (最近接偶数丸め)|
|61|CVT.W.S|Fs, Ft, - (I)|Ft = int(Fs_float) (最近接偶数丸め)|
|62|MOV.S|Fs, Ft, - (I)|Ft = Fs|
|63|SQRT.S|Fs, Ft, - (I)|Ft = sqrt(Fs)|

## 疑似命令
|命令番号|ニーモニック|引数|説明|
|---|---|---|---|
|x|MOV|Rd, Rs|Rd = Rs|
