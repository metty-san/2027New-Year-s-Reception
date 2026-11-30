# 7. iPad受付アプリ（Power Apps）

iPadのカメラでQRコードを読み取り、名簿リストに「受付日時」「受付担当」を記録します。QRを忘れた方向けに、受付番号・氏名・会社名での検索受付もできます。

## 7-1. アプリの作成

1. make.powerapps.com →［作成］→［空のアプリ］→［空のキャンバスアプリ］
2. 名前「賀詞交歓会_受付」、形式 **タブレット**
3. ［データ］→［データの追加］→ SharePoint → `賀詞交歓会_名簿`

## 7-2. 画面の部品

| 部品 | 名前 | 主な設定 |
|---|---|---|
| バーコードリーダー（［挿入］→［メディア］→「バーコード リーダー」） | `BarcodeReader1` | BarcodeType: `QRCode` |
| テキスト入力 | `txtSearch` | HintText: `受付番号・氏名・会社名で検索` |
| 縦型ギャラリー | `galGuests` | 検索結果の表示 |
| ラベル（大） | `lblResult` | 読取結果のメッセージ |
| ラベル | `lblCount` | 受付人数の表示 |
| テキスト入力 | `txtStaff` | 受付担当者名（端末ごとに入力） |

### アプリの OnStart
```powerfx
Set(varMsg, "QRコードを読み取ってください");
Set(varColor, Color.DimGray)
```

### BarcodeReader1.OnScan
```powerfx
With(
    { code: Trim(First(Self.Barcodes).Value) },
    With(
        { rec: LookUp('賀詞交歓会_名簿', Token = code) },
        If(
            IsBlank(rec),
                Set(varMsg, "該当する受付番号がありません：" & code);
                Set(varColor, Color.Red),
            !IsBlank(rec.CheckedInAt),
                Set(varMsg, rec.Title & " " & rec.Honorific & " は受付済みです（" & Text(rec.CheckedInAt, "hh:mm") & "）");
                Set(varColor, Color.Orange),
            // 受付実行
            Patch('賀詞交歓会_名簿', rec, { CheckedInAt: Now(), CheckedInBy: txtStaff.Text });
            Set(varMsg, "ようこそ　" & rec.Company & "　" & rec.Title & " " & rec.Honorific);
            Set(varColor, Color.Green)
        )
    )
)
```

### lblResult
- Text: `varMsg`
- Color: `varColor`
- Size: `32` 程度（受付の方からも見えるように）

### galGuests（QRを忘れた方向け）
- Items:
  ```powerfx
  If(
      Len(txtSearch.Text) < 2, [],
      Filter('賀詞交歓会_名簿',
          StartsWith(Token, txtSearch.Text) ||
          StartsWith(Title, txtSearch.Text) ||
          StartsWith(Company, txtSearch.Text))
  )
  ```
- ギャラリー内のラベル：`ThisItem.Company & " " & ThisItem.Title & "（" & ThisItem.Response.Value & "）"`
- ギャラリー内に「受付」ボタンを置き、OnSelect：
  ```powerfx
  If(
      !IsBlank(ThisItem.CheckedInAt),
          Set(varMsg, ThisItem.Title & " 様は受付済みです"); Set(varColor, Color.Orange),
      Patch('賀詞交歓会_名簿', ThisItem, { CheckedInAt: Now(), CheckedInBy: txtStaff.Text });
      Set(varMsg, "ようこそ　" & ThisItem.Company & "　" & ThisItem.Title & " " & ThisItem.Honorific);
      Set(varColor, Color.Green)
  )
  ```
  > 未回答・不参加の方が当日いらした場合も、このボタンで受付できます（当日飛び入りは賀詞交歓会あるある）。

### lblCount
```powerfx
"受付済み " & CountRows(Filter('賀詞交歓会_名簿', !IsBlank(CheckedInAt))) & " 名 ／ 参加予定 " & CountRows(Filter('賀詞交歓会_名簿', Response.Value = "参加")) & " 名"
```
> 件数カウントは委任の警告が出ることがありますが、名簿が2,000件以下なら問題ありません（［設定］→ データ行の制限を 2000 に変更）。

## 7-3. iPadへの配布

1. アプリを［保存］→［公開］→［共有］で受付担当者（団体アカウント）に共有
2. iPadに App Store から **Power Apps** をインストールし、団体アカウントでサインイン
3. アプリを開き、カメラへのアクセスを許可
4. 複数台で同時に使えます（記録は同じリストに集約。二重受付も「受付済み」と表示されます）

## 7-4. 当日のコツ

- **会場Wi-Fiを事前確認**。不安ならモバイルルーター or iPadのテザリングを予備に
- iPadは充電100%＋電源タップを用意。QRリーダーはカメラを使うので意外と電池を食べます
- 受付開始前に、事務局のテストQRで1回読み取り → そのテスト行の受付日時を消しておく
- 画面の明るさ最大、自動ロックは「なし」に設定

## 7-5. 終了後

リストを［エクスポート］→［CSVにエクスポート］すれば、出席者一覧・欠席者一覧がExcelで作れます。礼状送付や次回の名簿づくりにどうぞ。
