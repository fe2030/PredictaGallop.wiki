## システム概要
競馬予想AI。ネット上の情報をもとに機械学習を行い、独自の判断基準をもとに競馬における予想を行うシステム。

## システム構成
システム構成（後ほど修正）
* Windows11
* MySQL
* python
* LightGBM

## システムのフロー
システムフロー（後ほど作成）
1. 特定サイトにおいてクレイピングを行い、必要項目のデータをスCSV形式でダウンロードしてDBに登録する。<br>
2. DBに登録されたデータをもとにLightGBMを使い教師あり学習を実施して予想モデルを作成する。
3. 予想モデルをもとに次のレースの予想を行い、レース直前のオッズと照らし合わせてもっとも期待値の高い買い方を出力する。

## データ収集
[netkeiba.com](https://db.netkeiba.com/?rf=navi)

## 競馬基礎知識
[競馬基礎知識関係](https://github.com/fe2030/PredictaGallop/wiki/%E7%AB%B6%E9%A6%AC%E5%9F%BA%E7%A4%8E%E7%9F%A5%E8%AD%98%E9%96%A2%E4%BF%82)<br>
[競馬用語辞典](https://www.jra.go.jp/kouza/yougo/index.html)

## 参考サイト
[「機械学習で競馬予想」をガチで作る〜「予測してみた」で終わらせないAI開発〜](https://qiita.com/dijzpeb/items/db74aa9726aaf55201eb)<br>
[プログラミング初心者がChat gptを使って競馬AIを作った話](https://note.com/ladfk78952/n/n815386dd07f2)<br>
[Kaggler がよく使う「LightGBM」とは？【機械学習】](https://rightcode.co.jp/blog/information-technology/lightgbm-useful-for-kaggler)<br>
[agusblog](https://agusblog.net/ai-keiba-predict/)<br>
[AISS BLOG](https://aissblog.com/about_development_keiba_ai_1)<br>
[競馬AI開発に役立つおすすめ書籍](https://aissblog.com/recommend_books)<br>
[stockedge.jpの技術メモ](https://stockedge.hatenablog.com/entry/2016/01/17/180919)<br>
[競馬予想 AI]https://github.com/aquakuma/keiba-AI