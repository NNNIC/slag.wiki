# 概要

C#からスクリプト内の特定ファンクションを実行する方法を説明

# 呼出し方

スクリプトをロードかつ実行後にファンクション名とパラメータを指定して呼び出す

<pre>
    var slag = slagunity.Create(gameObject);
    slag.load(ファイルパス);
    slag.Run(); //実行
    ：
    slag.CallFunc(ファンクション名,パラメータ配列);
</pre>

## パラメータ配列

パラメータ配列は、"object[]"<br>

### 例
<pre>
    var para = new object[3]{1,"hoge",false};
    slag.CallFunc("Hoge",para);
</pre>
