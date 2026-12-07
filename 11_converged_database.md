# 統合データベース活用アーキテクチャ

統合データベース(Converged Database)は多種多様なデータ種別、ワークロードを取り扱えるデータベースを指します。  
この章では金融機関における振込取引の不正検知・調査を題材に、統合データベースを活用したOCI構成例を紹介します。  
Autonomous AI Databaseにより、取引履歴・端末情報・位置情報・口座間の関係性などの多様なデータを同一データベースで管理し、用途別データベースへのETLやデータ同期を削減しながら、最新の業務データを用いたリアルタイム分析を行う構成を整理しています。
さらに、Select AI AgentとOCI Generative AIを活用した不正取引の自動調査・通知と、自然言語による調査担当者の判断支援も取り上げます。

この構成で確認できること
- Relational、JSON、Spatial、Graph、Vectorを組み合わせた不正検知・調査とSQL活用例
- 統合データベースによるデータ鮮度の向上、ETL・データ同期の削減、アーキテクチャの簡素化
- Select AI AgentとOCI Generative AIを活用した不正取引の自動調査・通知と自然言語による追加調査

<iframe class="speakerdeck-iframe" frameborder="0" src="https://speakerdeck.com/player/ffb2d814896841ada4c2bf33661b8b7d" title="11_OCI金融リファレンスアーキテクチャ_統合データベース活用アーキテクチャ" allowfullscreen="true" allow="web-share" style="border: 0px; background: padding-box padding-box rgba(0, 0, 0, 0.1); margin: 0px; padding: 0px; border-radius: 6px; box-shadow: rgba(0, 0, 0, 0.2) 0px 5px 40px; width: 100%; height: auto; aspect-ratio: 560 / 315;" data-ratio="1.7777777777777777"></iframe>

## Terraformスクリプト
Coming Soon

<script data-goatcounter="https://ojfsi.goatcounter.com/count"
        async src="//gc.zgo.at/count.js"></script>