---
title: "第7章：年間集計と項目別集計 ― 確定申告シーズンに効く形"
free: false
---

## 年間集計で求められる形

年間のまとめでは、月次とは違う形が求められます。

- 月別金額の一覧と、年間合計
- 経費の**項目別**合計と、年間経費合計
- 金額 − 経費 の差引

実務では、確定申告の転記元や、年次の振り返り資料として使う形です。本書では「集計結果オブジェクト」と「シートにそのまま書ける2次元配列」の両方を返す設計にします。

## 実装

```js
function aggregateYearly(dailyRows, expenseRows) {
  var years = {};
  var order = [];
  function ensure(y) {
    if (!years[y]) {
      years[y] = { year: y, total: 0, expense: 0, monthlyTotal: {}, expenseByCategory: {} };
      order.push(y);
    }
    return years[y];
  }
  dailyRows.forEach(function (r) {
    var t = ensure(r.date.slice(0, 4)); // 先頭4文字 = 年
    var s = r.main + r.extra + r.bonus;
    t.total += s;
    var m = r.date.slice(0, 7);
    t.monthlyTotal[m] = (t.monthlyTotal[m] || 0) + s;
  });
  (expenseRows || []).forEach(function (e) {
    var t = ensure(e.date.slice(0, 4));
    t.expense += e.amount;
    t.expenseByCategory[e.category] = (t.expenseByCategory[e.category] || 0) + e.amount;
  });
  order.sort();
  var list = order.map(function (y) {
    var t = years[y];
    t.profit = t.total - t.expense;
    return t;
  });
  return { years: list, csvRows: buildYearlyRows_(list) };
}

function buildYearlyRows_(yearList) {
  var rows = [['年', '区分', '項目', '金額（円）']];
  yearList.forEach(function (t) {
    Object.keys(t.monthlyTotal).sort().forEach(function (m) {
      rows.push([t.year, '金額', m + ' 合計', t.monthlyTotal[m]]);
    });
    rows.push([t.year, '金額', '年間合計', t.total]);
    Object.keys(t.expenseByCategory).sort().forEach(function (c) {
      rows.push([t.year, '経費', c, t.expenseByCategory[c]]);
    });
    rows.push([t.year, '経費', '年間経費合計', t.expense]);
    rows.push([t.year, '差引', '合計 − 経費', t.profit]);
  });
  return rows;
}
```

### 解説

- **入れ子のグループ化**が新しい要素です。年の中に「月別金額」と「経費項目別」という2種類の内訳マップを持ちます。`(t.monthlyTotal[m] || 0) + s` は「初出なら0から始める」というマップ集計の定型句です。
- `buildYearlyRows_` は、集計結果を「年・区分・項目・金額」の縦持ち（ロング形式）に変換します。区分でフィルタしたり、そのままピボットにかけたりできるため、**報告用の集計は縦持ちで出す**と応用が効きます。月次集計のような横持ち（1行＝1か月）とは、用途で使い分けます。
- 集計関数が「オブジェクト」と「表示用配列」の両方を返すのは、テストではオブジェクトを、シート出力では配列を使いたいからです。表示形式への変換を集計と分離しておくと、どちらの都合にも合わせられます。

## つまずきポイント

- **経費の項目名の表記ゆれ**：「通信費」と「通信料」のように項目名が揺れると、別項目として集計されます。項目別集計の精度は入力の統一にかかっています。対策は、入力シート側で項目列に**入力規則（プルダウン）**を設定すること。コードで寄せるより、入力時点で縛るほうが確実です。
- **年をまたぐデータの混在**：入力シートに複数年のデータが混ざっていても、`ensure` が年ごとに箱を作るため正しく分かれます。ただし出力シートは年が増えるほど縦に伸びます。数年分を超えたら、年ごとにファイルを分ける運用も検討してください。
- **税務判断は本書の範囲外**：この集計は「転記の補助」です。何が経費になるか、按分をどうするかといった判断は、税務署や税理士に確認してください。ツールは数字を揃えるところまでが役割です。
