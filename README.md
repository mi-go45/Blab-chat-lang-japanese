# Blab-chat-lang-japanese
PHPで動作する、いにしえの本格チャットツール[Blab!](https://justblab.com/)の日本語化パックです。
Blab！はrocket chat風？の激古のチャット（しかも無料版、有料版にわかれているから画像などは無料版では扱えない）ので、使っている人はごくごく少数だとは思いますが、一応支援として日本語化ファイル置いときます。
# 導入の仕方
>[!WARNING]
>UTF-8なので、shift-jisの転送方法では文字化けします。

/あなたのBlabフォルダ名/lang/ に**lang_japanese.utf8**を追加して、すでにあるはずのファイル***languages.php***の、$lang_list[]の下に
~~~
$lang_list[] = array('jp',    '日本語',           'lang_japanese.utf8');
~~~
を追加するか、もともとある***languages.php***を削除して、新しい**languages.php**を追加してください。（こっちのほうが確実）
# 設定の仕方
このままでは日本語にならないので、Blab！のログイン画面の下の言語設定から、**JP**を選択します。これでいけるはずです。

# 余談
言語設定では国旗が設定できていませんが、これは“requires base64 encoded SVG flag as CSS entry in the main CSS file”
「メインのCSSファイルの中に、base64エンコードされたSVGのフラグ（画像）を、CSSの記述として入れる必要がある」らしいからです。面倒なので更新して追加するつもりは一切ないです。
