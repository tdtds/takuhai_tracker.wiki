# IFTTT経由で通知を受け取るには
[IFTTT](https://ifttt.com/)はサービスどうしをつなぎあわせて、さまざまな自動化ができるサービスですが、宅配トラッカーではこの中の[Webhook](https://ifttt.com/maker_webhooks)という部品を使って通知先を自由に選べるようにできます。従来はPushbulletだけしか対応していませんでしたが、この仕組みを使えば[Slack](https://ifttt.com/slack)や[LINE](https://ifttt.com/line)のようなあなたが日常的に使っているサービスに宅配便の配送状況を通知させることができます。

まず、IFTTTのアカウントを取得します。その後、[Webhooks](https://ifttt.com/maker_webhooks)のページに行き、(もしまだConnectしていなければConnectしたあとで)右上の「Settings」をクリックします。

その先の「Account Info」の中にある「URL」に、「`https://maker.ifttt.com/use/【英数字の羅列】`」があります。この英数字の羅列がWebhookの「Key」です。これを宅配トラッカーの通知設定にある「IFTTT Webhook」にコピーし、SAVEボタンを押せば、宅配トラッカー側の設定は終わりです。

宅配トラッカーからIFTTTへの通知はされるようになったので、続いてそれをどのサービスで受け取るかの設定をする必要があります。

まず[New Applet](https://ifttt.com/create)に飛んで「✚this」をクリック。

「Choose a service」で「Webhooks」を検索し、Webhooksのアイコンをクリック。

「Choose trigger」で「Receive a web request」をクリック。

「Complete trigger fields」では「takuhai_tracker」を入力し、「Create Trigger」をクリック。

次は「✚that」をクリックします。

「Choose action service」で、こんどは通知をさせたいサービスを探します。自分が接続したいサービスが見つかったらアイコンをクリック(ここではTwitterを例にとります)。必要に応じてそのサービスへ「Connect」する画面を経由します。

サービスによっては、どのような通知(メッセージ)を送るか選べます。配達状況をツイートしてもしょうがないので、ここでは「Send a direct message to yourself」を選びました。

この先はサービスによって入力できる内容が異なります。自分で好きなようにメッセージを組み立てましょう。ポイントは「Add Ingredient」ボタンで、これを押すと接続元のサービス(宅配トラッカー)によって選べる変数が入力できます。宅配トラッカーでは以下の3つの変数が使えるようになっています。

* Value1 : 宅配サービス名と伝票番号
* Value2 : 配達状況とメモ
* Value3 : 自分のページのURL (現在は空)

これらを組み合わせて自分用のメッセージを組み立てましょう。終わったら「Create action」をクリック。

「Review and finish」でいま自分が作ったAppletに名前をつけて(「宅配トラッカーの通知をTwitter DMに送る」など)、「Finish」をクリックすれば完了です。