"using ・・・"にて名前空間を指定すると省略したクラス名でアクセスが可能です。  
省略された名前空間の解決をコンパイル中に行います。 静的に行うため間違いが発生する可能性があります。  
例えば・・  
<pre>
"using UnityEngine";
var mesh = "これは文字列です";
var n = mesh.length;
</pre>
  
コンパイル時には次のように間違った解釈になります。 
<pre>
"using UnityEngine";
var mesh = "これは文字列です";
var n = UnityEngine.Mesh.length;  // lengthは存在しない
</pre>
  
名前空間を変数に補完してメソッドの一致を確認せず割り当てます。この時、メソッドの確認はしません。
  
これを防ぐため、C#の変数名としては利用ができないドル記号($)を利用します。  
  
ドル記号を使った場合
<pre>
"using UnityEngine";
var $mesh = "これは文字列です";
var n = $mesh.length;
</pre>
  
この場合変換されず、正しく解釈されます。

参照 [[スクリプト仕様]]
