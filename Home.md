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
詳細は以下を参照<br>
[データ収集に関して](https://github.com/fe2030/PredictaGallop/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%8E%E9%9B%86%E3%81%AB%E9%96%A2%E3%81%97%E3%81%A6)<br>
JRA（日本中央競馬会）で含水量が発表されるようになったのは、2018年7月27日から。この情報は、競馬場の馬場状態をより正確に把握するために重要な要素
## 特徴量
[特徴量について](https://github.com/fe2030/PredictaGallop/wiki/%E7%89%B9%E5%BE%B4%E9%87%8F%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

## 競馬予測戦略
予測方法と購入方法の戦略<br>
[**着順予測戦略**](https://github.com/fe2030/PredictaGallop/wiki/%E7%9D%80%E9%A0%86%E4%BA%88%E6%B8%AC%E6%88%A6%E7%95%A5)<br>
[**馬券戦略**](https://github.com/fe2030/PredictaGallop/wiki/%E9%A6%AC%E5%88%B8%E6%88%A6%E7%95%A5)

戦略にあたっての知識<br>
[馬の特性](https://github.com/fe2030/PredictaGallop/wiki/%E9%A6%AC%E3%81%AE%E7%89%B9%E6%80%A7)<br>
[血統の主な馬](https://github.com/fe2030/PredictaGallop/wiki/%E8%A1%80%E7%B5%B1%E3%81%AE%E4%B8%BB%E3%81%AA%E9%A6%AC)<br>
[血統に関して](https://github.com/fe2030/PredictaGallop/wiki/%E8%A1%80%E7%B5%B1%E3%81%AB%E9%96%A2%E3%81%97%E3%81%A6)<br>
[Harvilleの公式](https://github.com/fe2030/PredictaGallop/wiki/Harville%E3%81%AE%E5%85%AC%E5%BC%8F)<br>
[Benterの論文](https://github.com/fe2030/PredictaGallop/wiki/Benter%E3%81%AE%E8%AB%96%E6%96%87)<br>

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
[競馬予想 AI](https://github.com/aquakuma/keiba-AI)<br>
[競馬予想で始めるデータ分析・機械学習](https://zenn.dev/dijzpeb/books/848d4d8e47001193f3fb/viewer/01_about)<br>