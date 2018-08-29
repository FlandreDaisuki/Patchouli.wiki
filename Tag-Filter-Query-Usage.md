[[English](#tag-filter-query-usage-wip)] - [[中文](#標籤過濾查詢式-開發中)]

# Tag Filter Query Usage (WIP)

Pure RexExp implementation before v4.1.x

Plan to implement *Tag Filter Query* on v4.2.0

## Basic

- `<space>||<space>`: **OR** operator, contains 2 space ` ` and 2 `|`
- `<space>&&<space>`: **AND** operator, contains 2 space ` ` and 2 `&`
- `{` and `}`: can group conditions as sub-expression to prevent mixed operator in the same level expression
- prefix`-`: **NOT** operator, will exclude image which has the tag
- prefix`+`: **DO** operator, will include image which has the tag
- prefix`+` can be omitted
- use the same operator in same level expression
- no nested group support
- if no **AND** or **OR** operator between (sub-)expression, **AND** operator will be used as default
- case insensitive

## Good Expression Examples

- `fate`
  - show images which one of tags contains `fate`
- `-fate`
  - hide images which one of tags contains `fate`
- `-R-18`
  - hide images which one of tags contains `R-18`
- `東方 && フラン` or `東方 フラン`
  - show images which one of tags contains `東方` and `フラン`
  - that will prevent showing フランケンシュタイン who is Fate character
- `パチュリー || フラン`
  - show images which one of tags contains `パチュリー` or `フラン`
- `東方 && {フラン || アリス}` or `東方 {フラン || アリス}`
  - show images which one of tags contains `フラン` or `アリス` and one of tags contains `東方`
- `A && B && C` or `A B C`
  - show images which one of tags contains `A` and `B` and `C`
- `A && {C || D || E} && -B` or `A -B {C || D || E}`
  - show images which one of tags contains `A` but not `B` and one of tags contains `C` or `D` or `E`
  - `A` and `-B` and `{C || D || E}` are the same level expression
  - `C` and `D` and `E` are the same level expression

## Bad Expression Examples

- `{東方 && {フラン && アリス}}`
  - Nested grouping
- `パチュリー ||フラン`
  - Bad operator, this will show images which one of tags contains `パチュリー` and `||フラン`
- `--フラン`
  - Bad operator, this will hide images which one of tags contains `-フラン`
- `A && -B || C`
  - use different operators in same level expression

# 標籤過濾查詢式 (開發中)

v4.1.x 以前使用正規表達式

v4.2.0 以後將改為標籤過濾查詢式

## 基本語法規則

- `<空白>||<空白>`：**或** 運算子，包含兩個空白` `及兩個`|`
- `<空白>&&<空白>`：**且** 運算子，包含兩個空白` `及兩個`&`
- `{` 和 `}`：可將判斷式組起來先判斷，同階級的判斷式不可同時混合 **或** 和 **且** 運算
- `-`字首：**非** 運算子，隱藏標籤包含關鍵字的圖片
- `+`字首：**是** 運算子，顯示標籤包含關鍵字的圖片
- `+`字首可忽略不寫
- 相同階級的判斷式只能同時為 **且** 或同時為 **或**
- 不支援巢狀`{}`
- 若關鍵字之間無判斷運算子，則預設為 **且**
- 大小寫沒有差別

## 正確例子

- `fate`
  - 顯示標籤包含`fate`的圖片
- `-fate`
  - 隱藏標籤包含`fate`的圖片
- `-R-18`
  - 隱藏標籤包含`R-18`的圖片
- `東方 && フラン` 或 `東方 フラン`
  - 顯示標籤包含`東方`且包含`フラン`的圖片
  - 用來避免找到關鍵字中也有`フラン`的 FGO 的 フランケンシュタイン
- `パチュリー || フラン`
  - 顯示標籤包含`パチュリー`或包含`フラン`的圖片
- `東方 && {フラン || アリス}` 或 `東方 {フラン || アリス}`
  - 顯示標籤包含`フラン`或包含`アリス`的圖片，而且標籤也都包含`東方`
- `A && B && C` or `A B C`
  - 顯示標籤同時包含 `A` 和 `B` 和 `C` 的圖片
- `A && {C || D || E} && -B` or `A -B {C || D || E}`
  - 顯示標籤包含 `A` 但不包含 `B`，而且標籤至少還包含`C` 或 `D` 或 `E` 其中一個的圖片
  - `A` 和 `-B` 和 `{C || D || E}` 屬於同階級判斷式
  - `C` 和 `D` 和 `E` 屬於同階級判斷式

## 錯誤例子

- `{東方 && {フラン && アリス}}`
  - 巢狀`{}`
- `パチュリー ||フラン`
  - 運算子使用錯誤，這會顯示標籤包含`パチュリー`及`||フラン`的圖片
- `--フラン`
  - 運算子使用錯誤，這會顯示標籤包含`-フラン`的圖片
- `A && -B || C`
  - 違反基本規則，相同階級的判斷式只能同時為 **且** 或同時為 **或**
