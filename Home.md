$OutputEncoding = [System.Text.Encoding]::GetEncoding('utf-8')

#System.Windows.Formsのインポート
add-type -AssemblyName System.Windows.Forms

#選択範囲をコピー
[System.Windows.Forms.SendKeys]::SendWait("^C")

#500ミリ秒スリープ
start-sleep -Milliseconds 500

#クリップボードの中身を変数に代入
$quote = Get-Clipboard

#クリップボードの中身を引用タグをつけてhtml形式に変換(body不要？)
Set-Clipboard -Value "<!doctype html><html><body><blockquote>$quote</blockquote></body></html>" -AsHtml