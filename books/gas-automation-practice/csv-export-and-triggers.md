---
title: "第9章：CSV出力と定期実行 ― ドライブ保存と時間主導型トリガー"
free: false
---

## 月次集計をCSV文字列にする

CSV化も純粋関数として書けます。集計結果を受け取り、文字列を返すだけです。

```js
function buildMonthlyCsv(monthlyRows) {
  var header = ['年月', '合計', '本体金額', '付随金額', '割増金額', '件数',
                '稼働時間（h）', '時間単価（円）', '1件単価（円）', '稼働日数', '経費合計', '差引'];
  var lines = [header.join(',')];
  monthlyRows.forEach(function (t) {
    lines.push([t.month, t.total, t.main, t.extra, t.bonus, t.count,
                t.hours, t.perHour, t.perCase, t.workDays, t.expense, t.gross].join(','));
  });
  return lines.join('\n');
}
```

## ドライブへ保存する

```js
function exportMonthlyCsv() {
  var csv = buildMonthlyCsv(aggregateMonthly(readDailyRows_(), readExpenseRows_()));
  var blob = Utilities.newBlob('﻿' + csv, 'text/csv',
    '月次集計_' + Utilities.formatDate(new Date(), 'Asia/Tokyo', 'yyyyMMdd') + '.csv');
  DriveApp.createFile(blob);
  SpreadsheetApp.getUi().alert('CSVをGoogleドライブに保存しました。');
}
```

`newBlob` の先頭にある `'﻿'` は **BOM** です。これを付けておくと、Excelで開いたときに文字化けしません（UTF-8のCSVをExcelが正しく解釈するための目印）。ファイル名には日付を入れて、出力のたびに別ファイルとして残るようにしています。バックアップ用途では上書きより履歴が残る形が安全です。

## 定期実行：時間主導型トリガー

「毎月1日に先月分まで集計し直す」のような定期実行は、時間主導型トリガーで設定します。まず、トリガーから呼ばれる専用の入口を用意します。

```js
function scheduledRefresh() {
  // メニュー操作と違い、UIがない文脈で動くため alert は使わない
  refreshMonthly();
  refreshWeekday();
  refreshYearly();
  Logger.log('scheduledRefresh done: ' + new Date().toISOString());
}
```

設定手順は、Apps Scriptのエディタ左側「トリガー」（時計アイコン）→「トリガーを追加」→ 実行する関数 `scheduledRefresh`、イベントのソース「時間主導型」、間隔を選択、です。

### 解説：UI文脈と非UI文脈を分ける

メニューから実行される関数は `SpreadsheetApp.getUi().alert()` が使えますが、トリガー実行時はUIが存在せず、alertを呼ぶとエラーになります。そのため `refreshAll`（alert付き、メニュー用）と `scheduledRefresh`（Loggerのみ、トリガー用）を分けています。**「人が押す入口」と「機械が呼ぶ入口」を分ける**のは、自動化を増やすときの基本パターンです。

## つまずきポイント

- **トリガーの実行上限**：GASには1回の実行時間の上限（通常6分）があります。本書の集計は一括読み取り・一括書き込みなので通常は余裕がありますが、行数が数万規模になったら、対象期間を絞るなどの分割を検討してください。
- **トリガーの所有者**：トリガーは設定した本人のアカウント権限で動きます。共有シートで他の人が設定したトリガーは、その人の権限と割り当て（クォータ）を消費します。運用担当を決めておくのが安全です。
- **CSVのカンマ問題**：項目名やメモにカンマが含まれると、単純な `join(',')` では列がずれます。本書の月次CSVは数値列のみで構成されるため安全ですが、文字列を含むCSVを作る場合は、値をダブルクォートで囲み内部のクォートを二重化する、いわゆるCSVエスケープが必要です。
