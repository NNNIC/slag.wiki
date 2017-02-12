"using ・・・"にて名前空間を指定すると省略したクラス名でアクセスが可能です。  
省略された名前空間の解決をコンパイル中に行います。 静的に行うため間違いが発生する可能性があります。  
例えば・・  
<pre>
"using UnityEngine";
var mesh = new mesh();
</pre>
  
コンパイル時には次のように間違った解釈になります。 
<pre>
"using UnityEngine";
var UnityEngine.Mesh = new UnityEngine.Mesh();
</pre>
  
名前空間の確認は状況を確認せずに行っているためです。  
  
これを防ぐため、C#の変数名としては利用ができないドル記号($)を利用します。  
  
ドル記号を使った場合
<pre>
"using UnityEngine";
var $mesh = new mesh();
</pre>
  
この場合、以下のように正しく解釈されます。

<pre>
"using UnityEngine";
var $mesh = new UnityEngine.Mesh();
</pre>


