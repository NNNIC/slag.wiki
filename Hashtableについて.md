# 概要

Hashtableの便利な機能の説明

# 代入について

以下のように使用

<pre>
var ht = Hashtable();
ht.str = "hoge";
ht.num = 567;

PrintLn(ht.str);   // 出力 hoge
PrintLn(ht.num);   // 出力 567

ht["cat"] = "Nya";
ht["inu"] = "One";

Dump(ht); // 出力 {cat:Nya,STR:hoge,inu:One,NUM:567}

</pre>

## 解説

組込関数 Hashtable()は "new System.Collections.Hashtable()"と同意<br>
2種類の方法で利用<br>
>1. 配列キーをメンバーとして
><pre> ht.str= "hoge"; </pre>
>2. 配列キーを添字として
><pre> ht["str"] = "hoge"</pre>

>> 注意 メンバで利用するときキーは大文字になるが添字の場合はそのままとなる<br>上記をDumpすると<br><pre>
Dump(ht);
{STR:hoge,str:hoge}
</pre>

## キーリストの取得

上記の手法により、通常の方法(ハッシュテーブルのkeysメンバ)で取得できない。<br>
よって、以下のビルトイン関数で取得。
<pre>
var ht = Hashtable();
ht.x = 10;
var keys = HashtableKeys(ht); // キーコレクション取得
</pre>



# 関数指定

ハッシュテーブルに関数の指定が可能。
関数の第一引数は必ず所属するハッシュテーブルの値となる。

<pre>
function callback($ht,$a,$b) //第一引数に所属するハッシュテーブル
{
    $ht.a = $a + " " +$b;
}

var $g_ht = Hashtable();
$g_ht.cb = callback;      //関数指定
$g_ht.cb("Hello","slag"); //呼出し
PrintLn($g_ht.a);         //出力  Hello slag

</pre>

# 解説

ハッシュテーブルの要素として関数を指定可能<br>
関数の第一引数は呼出し元のハッシュテーブル<br>









