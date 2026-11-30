# メールひな形

Power Automate の「メールの送信 (V2)」本文をコードビュー（`</>`）に切り替えて貼り付け、`{{ }}` を置き換えます。

| 置換キー | 置き換え先 |
|---|---|
| `{{COMPANY}}` `{{JOB_TITLE}}` `{{NAME}}` `{{HONORIFIC}}` | 動的コンテンツ：会社名・役職・氏名(Title)・敬称 |
| `{{TOKEN}}` | 受付番号（Token） |
| `{{QR_URL}}` | フロー④「QR画像URL」の出力 |
| `{{RESPONSE}}` `{{COUNT}}` | Formsの「ご本人のご出欠」／登録人数（手順4 ステップ9） |
| `{{PROXY_NOTE}}` | フロー④「代理受取の案内」の出力（本人宛てなら空） |
| `{{EVENT_DATE}}` `{{VENUE}}` `{{FEE}}` `{{DEADLINE}}` `{{QR_SEND_DATE}}` | 固定文字（開催情報） |
| `{{FORM_URL}}` | Formsの回答URL |
| `{{ORG_NAME}}` `{{STAFF_NAME}}` `{{TEL}}` `{{REPLY_EMAIL}}` | 団体・事務局情報 |

> 案内メールの時候の挨拶は12月配信想定（「師走の候」）です。配信月が変わる場合は差し替えてください。
