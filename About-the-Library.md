# APIについて
ライブラリを使用する場合は各APIの注意事項やドキュメンテーションをよく読んで使用してください。

# 関数について
使いたいソースコードで`import ApexTrackerPy`して、ApexTrackerPy.関数名(引数)で呼び出します。

引数の0番目には必ず使用するAPIのAPIキーが入るようになっています。その後の引数は関数に応じてプラットフォームやユーザー名などが入ります。

戻り値には独自クラス(`ApexTrackerPy.apexclass`)として返却されます。

値を取り出したいときはクラス変数を参照することで指定された値を取り出すことができます。
ほとんどがstr型ですが一部listやintなど別の型が入る関数もあります。

また、APIの全ての値をラップできていないところがあるため、その場合は`戻り値.row_json`で生のjsonを取りだすことができます。
`row_json`はdict型と同じように値を取り出すことができます。

# 言語について
`ApexTracerPy.LANG = "ja-JP"`

とするように言語を変更することができます
[対応言語一覧](https://github.com/nerrog/ApexTrackerPy/tree/master/ApexTrackerPy/lang)から対応している言語を見つけることができます