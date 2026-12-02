# 8. iPad受付アプリ（Power Apps）

iPadのカメラでQRコードを読み取り、参加者リストに「受付日時」「受付担当」を記録します。QRを忘れた方は検索で、当日飛び入りの方はその場で登録して受付できます。

## 8-1. アプリの作成
1. make.powerapps.com →［作成］→［空のアプリ］→［空のキャンバスアプリ］、名前「賀詞交歓会_受付」、形式 **タブレット**
2. ［データ］→［データの追加］→ SharePoint → `賀詞交歓会_参加者`
3. ［設定］→［全般］→ データ行の制限を `2000` に

## 8-2. 画面の部品

| 部品 | 名前 | 主な設定 |
|---|---|---|
| バーコードリーダー（［挿入］→［メディア］） | `BarcodeReader1` | BarcodeType: `QRCode` |
| テキスト入力 | `txtStaff` | 受付担当者名（端末ごとに入力） |
| ラベル（大） | `lblResult` | Text: `varMsg`／Color: `varColor`／Size: 32 |
| ラベル | `lblCount` | 受付人数 |
| テキスト入力 | `txtSearch` | HintText: `受付番号・氏名・会社名で検索` |
| 縦型ギャラリー | `galGuests` | 検索結果 |
| テキスト入力×2＋ボタン | `txtNewName` `txtNewCompany` `btnWalkIn` | 当日飛び入り登録 |

### App.OnStart
```powerfx
Set(varMsg, "QRコードを読み取ってください");
Set(varColor, Color.DimGray)
```

### BarcodeReader1.OnScan
```powerfx
With(
    { rec: LookUp('賀詞交歓会_参加者', Token = Trim(First(Self.Barcodes).Value)) },
    If(
        IsBlank(rec),
            Set(varMsg, "該当する受付番号がありません"); Set(varColor, Color.Red),
        rec.Status.Value = "キャンセル",
            Set(varMsg, rec.Title & " 様はキャンセル済みです。事務局へご確認ください"); Set(varColor, Color.Red),
        !IsBlank(rec.CheckedInAt),
            Set(varMsg, rec.Title & " 様は受付済みです（" & Text(rec.CheckedInAt, "hh:mm") & "）"); Set(varColor, Color.Orange),
        Patch('賀詞交歓会_参加者', rec, { CheckedInAt: Now(), CheckedInBy: txtStaff.Text });
        Set(varMsg, "ようこそ　" & rec.Company & "　" & rec.Title & " " & rec.Honorific); Set(varColor, Color.Green)
    )
)
```

### galGuests（QRを忘れた方）
- Items：
  ```powerfx
  If(Len(txtSearch.Text) < 2, [],
     Filter('賀詞交歓会_参加者',
        StartsWith(Token, txtSearch.Text) || StartsWith(Title, txtSearch.Text) || StartsWith(Company, txtSearch.Text)))
  ```
- 表示ラベル：`ThisItem.Company & " " & ThisItem.Title & "（" & ThisItem.Status.Value & If(IsBlank(ThisItem.CheckedInAt), "", "・受付済") & "）"`
- 「受付」ボタン OnSelect：
  ```powerfx
  If(
      !IsBlank(ThisItem.CheckedInAt),
          Set(varMsg, ThisItem.Title & " 様は受付済みです"); Set(varColor, Color.Orange),
      Patch('賀詞交歓会_参加者', ThisItem, { CheckedInAt: Now(), CheckedInBy: txtStaff.Text, Status: { Value: "有効" } });
      Set(varMsg, "ようこそ　" & ThisItem.Company & "　" & ThisItem.Title & " " & ThisItem.Honorific); Set(varColor, Color.Green)
  )
  ```

### btnWalkIn（当日飛び入り）OnSelect
```powerfx
Patch('賀詞交歓会_参加者', Defaults('賀詞交歓会_参加者'), {
    Title: txtNewName.Text,
    Company: txtNewCompany.Text,
    Honorific: "様",
    SendTo: "-",
    Source: { Value: "当日" },
    Status: { Value: "有効" },
    RegisteredBy: txtStaff.Text,
    CheckedInAt: Now(),
    CheckedInBy: txtStaff.Text
});
Set(varMsg, "ようこそ　" & txtNewCompany.Text & "　" & txtNewName.Text & " 様（当日登録）"); Set(varColor, Color.Green);
Reset(txtNewName); Reset(txtNewCompany)
```
> 当日登録の方（登録経路＝当日）はフロー④の送付対象から除外されるので、QRメールは飛びません。

### lblCount
```powerfx
"受付済み " & CountRows(Filter('賀詞交歓会_参加者', !IsBlank(CheckedInAt))) &
" 名 ／ 登録 " & CountRows(Filter('賀詞交歓会_参加者', Status.Value = "有効")) & " 名"
```

## 8-3. iPadへの配布
1. ［保存］→［公開］→［共有］で受付担当者（団体アカウント）に共有。あわせて受付担当者を **SharePointサイトのメンバー** に追加（アプリの共有だけでは参加者リストに書き込めず、当日受付が記録できない）。iPadでの読み取りテストは受付担当者本人のアカウントで行う
2. iPadに App Store から **Power Apps** をインストールし、団体アカウントでサインイン
3. アプリを開き、カメラへのアクセスを許可
4. 複数台で同時に使えます（記録は同じリストに集約、二重受付は「受付済み」と表示）

## 8-4. 当日のコツ
- **会場Wi-Fiを事前確認**。予備にモバイルルーター or テザリング
- iPadは充電100%＋電源タップ。カメラを使うので意外と電池を食べます
- 開始前にテストQRで1回読み取り → テスト行の受付日時を消しておく
- 画面の明るさ最大、自動ロック「なし」
