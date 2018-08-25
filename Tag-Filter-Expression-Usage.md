# Tag Filter Expression Usage (WIP)

Pure RexExp implementation before v4.1.x

Plan to implement *Tag Filter Expression* on v4.2.0

## Basic
* `<space>||<space>`: **OR** operator, contains 2 space ` ` and 2 `|`
* `<space>&&<space>`: **AND** operator, contains 2 space ` ` and 2 `&`
* `{` and `}`: can group conditions as sub-expression to prevent mixed operator in the same level expression
* prefix`-`: **NOT** operator, will exclude image which has the tag
* prefix`+`: **DO** operator, will include image which has the tag
* prefix`+` can be omitted
* use the same operator in same level expression
* no nested group support
* if no **AND** or **OR** operator between (sub-)expression, **AND** operator will be used as default
* case insensitive

## Good Expression Examples
* `fate`
  * show images which one of tags contains `fate`
* `-fate`
  * hide images which one of tags contains `fate`
* `-R-18`
  * hide images which one of tags contains `R-18`
* `東方 && フラン` or `東方 フラン`
  * show images which one of tags contains `東方` and `フラン`
  * that will prevent showing フランケンシュタイン who is Fate character
* `パチュリー || フラン`
  * show images which one of tags contains `パチュリー` or `フラン`
* `東方 && {フラン || アリス}` or `東方 {フラン || アリス}`
  * show images which one of tags contains `フラン` or `アリス` and one of tags contains `東方`
* `A && B && C` || `A B C`
  * show images which one of tags contains `A` and `B` and `C` 
* `A && {C || D || E} && -B` || `A -B {C || D || E}`
  * show images which one of tags contains `A` and `B` and one of tags contains `C` or `D` or `E`
  * `A` and `-B` and `{C || D || E}` are the same level expression
  * `C` and `D` and `E` are the same level expression

## Bad Expression Examples
* `{東方 && {フラン || アリス}}`
  * Nested grouping
* `パチュリー ||フラン`
  * Bad operator, this will show images which one of tags contains `パチュリー` and `||フラン`
* `--フラン`
  * Bad operator, this will hide images which one of tags contains `-フラン`
* `A && -B || C`
  * use different operators in same level expression