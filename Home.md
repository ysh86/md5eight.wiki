md5eight
===========================================

VOGUE port
-------------------------------------------
8-bit ALU で MD5 を計算するツールを c で実装しました。
それを SHARP のポケコン PC-E500 シリーズ向けのコンパイラ VOGUE Ver1.02 に [移植](https://github.com/ysh86/md5eight/tree/vogue_port) しました。

きっかけは、Windows 上で動く E500 のエミュレータ向けに実機の ROM が当然必要になるのですが、吸出しに不安があり本当に正しくダンプできているかを確認したかったからです。実機上で S3領域:256KB = 0xC0000 - 0xFFFFF のチェックサムを求めれば確実だろうと思い、実装してみました。

ビルド方法
-------------------------------------------
PLINK をインストールしたエミュレータ上で VOGUE ver1.02 を実行:
```
LOADM"L:VOGUE
CALL &B9800 "-SL:MD5.C -FL:MD5
 395: Compile end  [ End = $BD500 ]
INIT"L:D
>
```

[MD5](https://github.com/ysh86/md5eight/raw/vogue_port/MD5) はこの方法でビルドしたバイナリです。ちなみに:
```
$ md5sum MD5
8994fe6653e9dade4b6f6787117c1712  MD5
$ ./md5eight MD5
8994fe6653e9dade4b6f6787117c1712  MD5
```

実行
-------------------------------------------------
先ほどのバイナリを実機に転送 & `CALL &B9800` すると、1時間半ぐらいで、

![on PC-E550](https://github.com/ysh86/md5eight/raw/vogue_port/result/2021-02-07.jpg)

エミュレータ上では、

![on emu](https://github.com/ysh86/md5eight/raw/vogue_port/result/2021-02-07.png)

結果
--------------------------------------------------
|machine|S3 ROM ver|CRC32|MD5|
|-------|-------|-----|------|
|PC-E550|7.5    |`4d6dfcb9`|`db9d8492a25abfec6654832eb355f049`|
|PC-E500|?.?    |`?`|`?`|
