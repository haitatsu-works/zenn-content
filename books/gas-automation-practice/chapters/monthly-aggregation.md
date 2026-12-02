---
title: "第5章：月次集計を純粋関数で書く ― 本書の中核"
free: false
---

## 純粋関数とは何か

「純粋関数」とは、**同じ入力には必ず同じ出力を返し、外部の状態（シートなど）に触らない関数**のことです。本書では集計ロジックをすべて純粋関数として書きます。

```js
// 入力：行オブジェクトの配列　出力：月次集計の配列。それ以外には触らない
var monthly = aggregateMonthly(dailyRows, expenseRows);
```

この形にしておくと、シートが無くてもテストできますし、「入力シートの読み取りが悪いのか、計算が悪いのか」を切り分けられます。

## 月次集計の実装

```js
function aggregateMonthly(dailyRows, expenseRows) {
  var map = {};
  var order = [];
  function ensure(m) {
    if (!map[m]) {
      map[m] = { month: m, total: 0, main: 0, extra: 0, bonus: 0,
                 count: 0, minutes: 0, days: {}, expense: 0 };
      order.push(m);
    }
    return map[m];
  }
  dailyRows.forEach(function (r) {
    var t = ensure(r.date.slice(0, 7)); // 'yyyy-MM-dd' の先頭7文字 = 年月
    t.main += r.main;
    t.extra += r.extra;
    t.bonus += r.bonus;
    t.count += r.count;
    t.minutes += r.minutes;
    t.days[r.date] = true; // 稼働日数のカウント用
  });
  (expenseRows || []).forEach(function (e) {
    ensure(e.date.slice(0, 7)).expense += e.amount;
  });
  order.sort();
  return order.map(function (m) {
    var t = map[m];
    t.total = t.main + t.extra + t.bonus;
    t.hours = Math.round((t.minutes / 60) * 10) / 10;
    t.perHour = t.minutes > 0 ? Math.round(t.total / (t.minutes / 60)) : 0;
    t.perCase = t.count > 0 ? Math.round(t.total / t.count) : 0;
    t.workDays = Object.keys(t.days).length;
    t.gross = t.total - t.expense;
    delete t.days;
    return t;
  });
}
```

### 解説：3つのテクニック

1. **グループ化は「マップ＋出現順リスト」**：`map` に年月をキーとして集計箱を用意し、`order` に出現順を記録、最後に `order.sort()` します。`yyyy-MM` は辞書順＝時系列順なので、これで月が昇順に並びます。日次と経費で「その月に日次記録が無く経費だけある」ケースも、`ensure` を共用することで漏れなく拾えます。
2. **稼働日数は「日付の集合」で数える**：`t.days[r.date] = true` と日付をキーに入れておき、最後にキーの数を数えます。同じ日に複数行あっても1日として数えられます。行数＝日数と決めつけないのがポイントです。
3. **ゼロ除算は必ずガードする**：時間単価は「分が0なら0」、1件単価は「件数が0なら0」。休業月や、金額のみの行があると分母が0になります。割り算の前には常に分母チェックを入れる癖をつけてください。

## 動作確認用の小さな入力で確かめる

純粋関数なので、次のような架空の小さな入力で手計算と照合できます。

```js
var daily = [
  { date: '2026-11-02', main: 8000, extra: 200, bonus: 1000, count: 14, minutes: 360 },
  { date: '2026-11-03', main: 7500, extra: 0,   bonus: 500,  count: 13, minutes: 330 }
];
var expense = [ { date: '2026-11-05', category: '消耗品', amount: 1980 } ];
Logger.log(JSON.stringify(aggregateMonthly(daily, expense)));
// 期待値：month '2026-11', total 17200, count 27, minutes 690,
//         hours 11.5, perHour 1496（17200÷11.5時間を四捨五入）, perCase 637,
//         workDays 2, expense 1980, gross 15220
```

期待値をコメントに書いておくのがコツです。「なんとなく正しそう」ではなく、検算できる形で残します。本格的なテスト方法は第10章で扱います。

## つまずきポイント

- **月のキーの取り違え**：`r.date.slice(0, 7)` は日付が `yyyy-MM-dd` に正規化されている前提です。第4章の正規化を経ていない生データを渡すと、`2026/11` のようなキーが混ざり、月が分裂します。正規化→集計の順序は崩さないでください。
- **浮動小数点の誤差**：時間の換算（分→時間）は `Math.round(... * 10) / 10` で小数第1位に丸めています。丸めのタイミングを決めておかないと、表示とCSVで微妙に違う数字が出ます。
- **集計箱に作業用フィールドが残る**：`days` は作業用なので、返す前に `delete t.days` で消しています。出力側（シート書き込み）が想定外のフィールドに惑わされないための小掃除です。
