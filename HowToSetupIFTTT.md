# IFTTT経由で通知を受け取るには
[IFTTT](https://ifttt.com/)はサービスどうしをつなぎあわせて、さまざまな自動化ができるサービスですが、宅配トラッカーではこの中の[Webhook](https://ifttt.com/maker_webhooks)という部品を使って通知先を自由に選べるようにできます。従来はPushbulletだけしか対応していませんでしたが、この仕組みを使えば[Slack](https://ifttt.com/slack)や[LINE](https://ifttt.com/line)のようなあなたが日常的に使っているサービスに宅配便の配送状況を通知させることができます。

まず、IFTTTのアカウントを取得します。その後、[Webhooks](https://ifttt.com/maker_webhooks)のページに行きます。まだConnectしていなければConnectしてください。その後、右上の「Settings」をクリックします。

![WebhooksへConnets](https://lh3.googleusercontent.com/-3egyVwGVsDs/WfxcXX0Vh9I/AAAAAAAChGY/uc1sf9zu3w4WrB9rNWk0vLcZiAbw4Mz3ACE0YBhgL/%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%2B2017-11-03%2B20.50.06.png)

その先の「Account Info」の中にある「URL」に、「`https://maker.ifttt.com/use/【英数字の羅列】`」があります。この英数字の羅列がWebhookの「Key」です。下の図の場合「cy9GAqz8fbOP-o-DjhWBSB」がそれです。これを宅配トラッカーの通知設定にある「IFTTT Webhook」にコピーし、SAVEボタンを押せば、宅配トラッカー側の設定は終わりです。

![Webhookのkeyを取得する](https://lh3.googleusercontent.com/-qTeRYyqHF-8/WfxcXXC12KI/AAAAAAAChGY/anoruq63bZMl7GSpssoQdrbo2yim0RNJgCE0YBhgL/%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%2B2017-11-03%2B20.50.49.png)

宅配トラッカーからIFTTTへの通知はされるようになったので、続いてそれをどのサービスで受け取るかの設定をする必要があります。

まず[New Applet](https://ifttt.com/create)に飛んで「✚this」をクリック。

![New Appletで「+this」をクリック](https://lh3.googleusercontent.com/-iJdZWCDINj8/WfxcXZnCpLI/AAAAAAAChGY/R1oss84LhNQLL-MXTMQUQem3EE0jYfbjACE0YBhgL/%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%2B2017-11-03%2B20.55.37.png)

「Choose a service」で「Webhooks」を検索し、Webhooksのアイコンをクリック。

![Choose a serviceでWebhookを探す](https://lh3.googleusercontent.com/-1BTgA1Uy8dM/WfxcXb2_ReI/AAAAAAAChGY/V73ztY9rwccD3vtF-5rZwnvO2wfUmJ18gCE0YBhgL/%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%2B2017-11-03%2B20.55.46.png)

「Choose trigger」で「Receive a web request」をクリックし、続く「Complete trigger fields」では「takuhai_tracker」を入力して「Create Trigger」をクリック。

![Event Nameに「takuhai_tracker」を入力](https://lh3.googleusercontent.com/-tWQpKQ-7jxw/WfxcXVdeiGI/AAAAAAAChGY/cZVXC-oBvXgrbAxWQjxnnyKjjKIs7AnHQCE0YBhgL/%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%2B2017-11-03%2B20.56.39.png)

次は「✚that」をクリックします。

![「+that」](https://lh3.googleusercontent.com/-XqVklFI0SkU/WfxcXasqRNI/AAAAAAAChGY/xuhlKBoYaRQADjfYH2KRnY56zIFHebFOgCE0YBhgL/%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%2B2017-11-03%2B20.56.53.png)

「Choose action service」で、こんどは通知をさせたいサービスを探します。自分が接続したいサービスが見つかったらアイコンをクリック(ここではTwitterを例にとります)。必要に応じてそのサービスへ「Connect」する画面を経由します。

![通知先のサービスとして「Twitter」を選択](https://lh3.googleusercontent.com/-473PUzrtNtU/WfxcXcnsg8I/AAAAAAAChGY/NZSkm6G3d60AM51K8xk7wTvQO-RSTdIIQCE0YBhgL/%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%2B2017-11-03%2B20.57.15.png)

サービスによっては、どのような通知(メッセージ)を送るか選べます。配達状況をツイートしてもしょうがないので、ここでは「Send a direct message to yourself」を選びました。

![TwitteのDMを使う](https://lh3.googleusercontent.com/-PzQIE2AGIXw/WfxcXTlfurI/AAAAAAAChGY/Yssela_ZnLQZnF16IDcFExZ90G-jons0ACE0YBhgL/%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%2B2017-11-03%2B20.57.24.png)

この先はサービスによって入力できる内容が異なります。自分で好きなようにメッセージを組み立てましょう。ポイントは「Add Ingredient」ボタンで、これを押すと接続元のサービス(宅配トラッカー)によって選べる変数が入力できます。宅配トラッカーでは以下の3つの変数が使えるようになっています。

* Value1 : 宅配サービス名と伝票番号
* Value2 : 配達状況とメモ
* Value3 : 自分のページのURL (現在は空)

これらを組み合わせて自分用のメッセージを組み立てましょう。終わったら「Create action」をクリック。

![Value1とValue2でメッセージを組み立て](https://lh3.googleusercontent.com/-X4Ri9yTZmc4/WfxcXUAQPOI/AAAAAAAChGY/81GLIyUPSxcbscloZH8ugxLhQrIaoeUaQCE0YBhgL/%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%2B2017-11-03%2B20.57.39.png)

「Review and finish」でいま自分が作ったAppletに名前をつけて(「宅配トラッカーの通知をTwitter DMに送る」など)、「Finish」をクリックすれば完了です。

![Appletに名前をつける](https://lh3.googleusercontent.com/-k2lyYixrtfY/WfxcXcS4fxI/AAAAAAAChGY/Fd8c6JuGyBA2gOYovNmnJXshEdI4WIFTACE0YBhgL/%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%2B2017-11-03%2B20.58.09.png)

完成したAppletが「on」になっていることを確認しましょう。これで宅配トラッカーの通知がTwitterで届くようになるはずです。この他に、SlackやLINEなど、通知先として選択できるサービスならなんでも設定できるようになります。

![完成！](https://lh3.googleusercontent.com/-bMp4koskKS0/WfxcXZtbk8I/AAAAAAAChGY/LH3Vb_wblx4D0Rx-FxkhSZQZ-wTWp-USQCE0YBhgL/%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%2B2017-11-03%2B20.58.37.png)