---
title: "第8章：出力層 ― シート書き込みとグラフ生成"
free: false
---

## 書き込みの原則：一括で書く

読み取りと対称に、書き込みも**一括**が原則です。集計結果を2次元配列に組み立ててから、`setValues` で一度に書きます。

```js
function writeSheet_(name, rows) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName(name);
  if (!sheet) sheet = ss.insertSheet(name); // 無ければ作る
  sheet.clear();
  if (rows.length > 0) {
    sheet.getRange(1, 1, rows.length, rows[0].length).setValues(rows);
  }
}
```

出力シートは「毎回まっさらにして書き直す」前提です。入力シートと違い、人が手で直す場所ではないので、`clear()` してから書くのが正解です。これにより、データが減った月に古い行が残る事故が防げます。

## refresh関数群：集計と出力をつなぐ

```js
function refreshMonthly() {
  var monthly = aggregateMonthly(readDailyRows_(), readExpenseRows_());
  var rows = [['年月', '合計', '本体金額', '付随金額', '割増金額', '件数',
               '稼働時間（h）', '時間単価（円）', '1件単価（円）', '稼働日数', '経費合計', '差引']];
  monthly.forEach(function (t) {
    rows.push([t.month, t.total, t.main, t.extra, t.bonus, t.count,
               t.hours, t.perHour, t.perCase, t.workDays, t.expense, t.gross]);
  });
  writeSheet_(SHEET_MONTHLY, rows);
}

function refreshWeekday() {
  var data = aggregateWeekday(readDailyRows_());
  var rows = [['曜日', '合計', '件数合計', '稼働日数', '1日平均件数', '1日平均金額']];
  data.forEach(function (d) {
    rows.push([d.weekday, d.total, d.count, d.workDays, d.avgCountPerDay, d.avgTotalPerDay]);
  });
  writeSheet_(SHEET_WEEKDAY, rows);
}

function refreshYearly() {
  writeSheet_(SHEET_YEARLY, aggregateYearly(readDailyRows_(), readExpenseRows_()).csvRows);
}
```

見出し行はrefresh側で持ちます。「どの列を、どの順で、どの名前で出すか」は表示の関心事であり、集計層には持ち込まない、という線引きです。

## グラフ生成

```js
function createCharts() {
  refreshMonthly();
  refreshWeekday();
  var ss = SpreadsheetApp.getActiveSpreadsheet();

  var monthly = ss.getSheetByName(SHEET_MONTHLY);
  monthly.getCharts().forEach(function (c) { monthly.removeChart(c); }); // 既存を消す
  if (monthly.getLastRow() >= 2) { // データ行があるときだけ
    var chart1 = monthly.newChart()
      .setChartType(Charts.ChartType.COLUMN)
      .addRange(monthly.getRange(1, 1, monthly.getLastRow(), 2)) // 年月・合計
      .setMergeStrategy(Charts.ChartMergeStrategy.MERGE_COLUMNS)
      .setTransposeRowsAndColumns(false)
      .setNumHeaders(1)
      .setOption('title', '月次合計')
      .setOption('legend', { position: 'none' })
      .setPosition(1, 14, 0, 0)
      .build();
    monthly.insertChart(chart1);
  }
  // 曜日別グラフも同様に作成（完成コード参照）
  SpreadsheetApp.getUi().alert('グラフを作成しました（月次集計・曜日別集計シート）。');
}
```

### 解説

- グラフ作成の前に集計を更新しています。古い集計の上にグラフだけ作り直す、という中途半端な状態を作らないためです。
- 既存グラフをすべて消してから作り直します。`insertChart` は追加専用なので、消し忘れると実行のたびにグラフが増殖します。
- `setNumHeaders(1)` で1行目を見出しとして扱い、`addRange` には見出しを含めて渡すのが、系列名を正しく付けるコツです。

## つまずきポイント

- **`setValues` の行列サイズ不一致**：範囲の行数・列数と配列のサイズが1つでも違うとエラーになります。各行の要素数をそろえること。特に見出し行とデータ行の列数は必ず一致させてください。
- **グラフの位置がデータに重なる**：`setPosition(行, 列, ...)` で、データ範囲の右側（例：14列目）に置くと重なりません。列数は集計の列数に合わせて調整してください。
- **clear() で書式も消える**：`sheet.clear()` は書式も含めて消去します。出力シートに手作業の装飾（色付けなど）をしても、更新のたびに消えます。装飾したければ、書き込み後にコードで書式を設定するのが筋です（列幅の自動調整程度に留めるのが現実的です）。
