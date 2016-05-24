# DataSourceモジュールについての仕様案

## 背景
E-Cellはマルチ-(アルゴリズム, 時間スケール, 空間表現)を扱う生化学シミュレーション環境である。
E-Cellの今後の方針の一つとしてシミュレーションモデルの規模の拡大がある。
しかしながらこれまでモデルの作成に必要なデータの取得は手作業で行われており、モデルデータソース取得支援の仕組みが必要となった。

## 目的

DataSourceはデータベースなどE-Cell4外部の情報源に対する統合的なインターフェイスを提供することを目的とする.

例1: Speciesが表現する分子の情報をデータベースから取得する. これにより, モデラはSpeciesが実際意味するものを情報として付与することができる.

```python
sp = Species('X')
sp.set_attribute('some_database_id', 'id_of_X')
ds = SomeDatabaseDataSource()
print(ds.find({'id': sp.get_attribute('some_database_id')}))
```

例2: データベースからある生物の有する代謝ネットワークを取得する. これにより, モデラはデータベースの情報をもとに大規模なモデルを生成することができる.

例3: SBMLなどの外部ファイルから情報を取得する. SBMLをそのままE-Cell4で計算することが目的**ではなく**情報源として用いる.

## 実装

DataSourceはジェネレータとして機能する.

例1:

```python
ds = SomeDatabaseDataSource()
with reaction_rules():
    for mrna in ds.find({'type': 'operon'}):
        ~mrna > mrna | k1
        for protein in ds.find({'type': 'cds', 'operon': operon}):
            mrna > mrna + protein | k2
```

## 目標

* UniProt: Speciesは多くの場合タンパク質をあらわしているため. また, UniProtはデータベースとしての規格に厳密であり, 例外が少ないだろうという期待がある.
* BioCyc: 反応ネットワークの情報を取得する.

## 問題点, 課題

* RDFをどう取り入れるか?
* Simulation pipelineに実験データを組み込んで **datasourceからgenerateしたmodelの妥当性の検証** まで行うか?

## 参考文献

* Annotation of rule-based models with formal semantics to enable creation, analysis, reuse and visualization. [PMID 26559508](http://www.ncbi.nlm.nih.gov/pubmed/26559508)