---
title: "第3章：シートデータを読み取る ― 2次元配列から行オブジェクトへ"
free: false
---

## getDataRange().getValues() が出発点

GASでシートを読む基本は、次の1行です。

```js
var values = sheet.getDataRange().getValues();
```

戻り値は2次元配列で、`values[行][列]` の形をしています。1行目（`values[0]`）は見出し行です。ここで大事な原則が1つあります。

:::message
**セルを1つずつ読まない。** `getRange(row, col).getValue()` をループで呼ぶ書き方は、行数が増えると目に見えて遅くなります。データ範囲を一括で配列に取り込み、以降は配列だけを相手にするのがGASの鉄則です（第10章でも触れます）。
:::

## 読み取り層：parse関数で行オブジェクトに変換する

2次元配列のまま集計すると、`v[1]` や `v[4]` のような「列番号頼り」のコードになり、列の意味が追えなくなります。そこで、読み取りの直後に**名前付きのオブジェクト**へ変換します。

```js
function readDailyRows_() {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_DAILY);
  if (!sheet) throw new Error('シート「' + SHEET_DAILY + '」が見つかりません。');
  return parseDailyValues_(sheet.getDataRange().getValues());
}

function readExpenseRows_() {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_EXPENSE);
  if (!sheet) return []; // 経費シートは任意：なければ空でよい
  return parseExpenseValues_(sheet.getDataRange().getValues());
}

function parseDailyValues_(values) {
  var rows = [];
  for (var i = 1; i < values.length; i++) { // i=1：見出し行を読み飛ばす
    var v = values[i];
    var date = normalizeDate_(v[0]);
    if (!date) continue; // 日付が解釈できない行はデータではない
    rows.push({
      date: date,
      main: toNumber_(v[1]),
      extra: toNumber_(v[2]),
      bonus: toNumber_(v[3]),
      count: toNumber_(v[4]),
      minutes: toNumber_(v[5])
    });
  }
  return rows;
}

function parseExpenseValues_(values) {
  var rows = [];
  for (var i = 1; i < values.length; i++) {
    var v = values[i];
    var date = normalizeDate_(v[0]);
    if (!date) continue;
    rows.push({
      date: date,
      category: String(v[1] || 'その他'),
      amount: toNumber_(v[2])
    });
  }
  return rows;
}
```

`normalizeDate_` と `toNumber_` は次章で実装します。ここでは「日付は `yyyy-MM-dd` 文字列に、金額は数値に正規化される」とだけ押さえてください。

### 解説：設計の意図

- **「シートを読む関数」と「配列を変換する関数」を分けている**のがポイントです。`parseDailyValues_` は2次元配列を受け取るだけなので、GAS環境の外でもテストできます（第10章）。`readDailyRows_` は薄いラッパーです。
- 関数名末尾のアンダースコア（`_`）は、GASの慣習で「内部用（ライブラリ公開時に外から見せない）」ことを示します。必須ではありませんが意図が伝わります。
- 経費シートが無い場合はエラーにせず空配列を返しています。「任意の入力は、無ければ無いで進める」ほうが、利用者が段階的に使い始められます。一方、日次記録シートが無いのは設計ミスなので、こちらは明確にエラーにしています。**止めるべきところと、進めるべきところを区別する**のも設計です。

## つまずきポイント

- **空行が混ざる**：シート末尾の空行は `getDataRange()` に含まれることがあります。日付が解釈できない行を `continue` で飛ばす設計にしておけば、空行は自然に除外されます。「空行対策」を別途書く必要がありません。
- **見出し行まで集計してしまう**：ループ開始を `i = 1` にするのを忘れると、見出しの文字列がデータに混ざります。金額は `toNumber_` で0に落ちるためエラーにならず、**静かに数字がずれる**のが厄介です。本書の形（parse関数に見出しスキップを内蔵）を守ってください。
- **列を増やしたのに集計が変わらない**：parse関数の対応付け（`v[5]` など）も一緒に直す必要があります。列の追加は「シート」「parse」「集計」の3か所セットで考えます。
