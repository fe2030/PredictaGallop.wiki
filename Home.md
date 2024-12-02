## システム概要
競馬予想AI。ネット上の情報をもとに機械学習を行い、独自の判断基準をもとに競馬における予想を行うシステム。

## システム構成
システム構成（後ほど修正）
* Windows11
* python
* LightGBM

## システムのフロー
システムフロー（後ほど作成）
1. データ収集:「netkeiba.com」において対象レースに対してスクレイピングを行い、必要項目のデータをスCSV形式でダウンロードする。<br>
2. 予測モデル作成:CSVデータをもとにLightGBMを使い、予測もモデルの作成を行う。
3. 馬券購入:予想モデルをもとに次のレースの予想を行い、レース直前(10分前)のオッズと照らし合わせて一定の期待値を超えていた場合に馬券を自動購入する。

## データ収集
以下のサイトより、必要データを取得する。<br>
[netkeiba.com](https://db.netkeiba.com/?rf=navi)<br>

netkeiba各レースのURL構造<br>
<br>
![image](https://github.com/fe2030/PredictaGallop/assets/147333828/71f8f96e-39c8-41a0-be01-723513016ec4)<br>
それぞれの数字は「西暦」「競馬場番号」「開催何回目か」「開催何日目か」「何レースか」を表している。<br>
<br>
競馬場番号に関して<br>
| 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| 札幌 | 函館 | 福島 | 新潟 | 東京 | 中山 | 中京 | 京都 | 阪神 | 小倉 |


他のそれぞれの数字は以下のように考えれば大丈夫<br>
開催は1回～6回<br>
開催日は1日目～12日目<br>
レースは1R~12R<br>

必要データ<br>
[必要データに関して]()（後ほど作成）を参照<br>
## 競馬基礎知識
[競馬基礎知識関係](https://github.com/fe2030/PredictaGallop/wiki/%E7%AB%B6%E9%A6%AC%E5%9F%BA%E7%A4%8E%E7%9F%A5%E8%AD%98%E9%96%A2%E4%BF%82)<br>
[競馬用語辞典](https://www.jra.go.jp/kouza/yougo/index.html)

## 競馬予測戦略
[血統に関して](https://github.com/fe2030/PredictaGallop/wiki/%E8%A1%80%E7%B5%B1%E3%81%AB%E9%96%A2%E3%81%97%E3%81%A6)<br>

## 参考サイト
[「機械学習で競馬予想」をガチで作る〜「予測してみた」で終わらせないAI開発〜](https://qiita.com/dijzpeb/items/db74aa9726aaf55201eb)<br>
[プログラミング初心者がChat gptを使って競馬AIを作った話](https://note.com/ladfk78952/n/n815386dd07f2)<br>
[Kaggler がよく使う「LightGBM」とは？【機械学習】](https://rightcode.co.jp/blog/information-technology/lightgbm-useful-for-kaggler)<br>
[agusblog](https://agusblog.net/ai-keiba-predict/)<br>
[AISS BLOG](https://aissblog.com/about_development_keiba_ai_1)<br>
[競馬AI開発に役立つおすすめ書籍](https://aissblog.com/recommend_books)<br>
[stockedge.jpの技術メモ](https://stockedge.hatenablog.com/entry/2016/01/17/180919)<br>
[競馬予想 AI](https://github.com/aquakuma/keiba-AI)<br>
[競馬予想で始めるデータ分析・機械学習](https://zenn.dev/dijzpeb/books/848d4d8e47001193f3fb/viewer/01_about)<br>