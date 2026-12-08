# コンタクトセンター

電話・チャット・FAQを連携する、金融機関向けのオムニチャネルコンタクトセンターの構成例です。  
既存のコンタクトセンターとOracle Service Cloud、OCIのデータ分析サービスを組み合わせ、顧客対応の継続性と応対データの活用を検討できます。
顧客窓口や折り返し電話などの業務を想定し、災害時の切替構成と、応対記録・アンケート・チャット記録からサービス改善につなげる分析基盤を紹介します。

この構成で確認できること
- 電話、有人チャット、チャットボット、FAQを組み合わせた顧客接点の構成
- マルチリージョン構成と、災害時の音声回線・インターネット接続の切替
- Autonomous AI DatabaseとOracle Analytics CloudによるVoC（顧客の声）・応答率・稼働状況の分析


<iframe class="speakerdeck-iframe" frameborder="0" src="https://speakerdeck.com/player/d9d2bf98906c4c3cbd1463f5517ce365" title="03_OCI金融リファレンスアーキテクチャ_コンタクトセンター" allowfullscreen="true" allow="web-share" style="border: 0px; background: padding-box padding-box rgba(0, 0, 0, 0.1); margin: 0px; padding: 0px; border-radius: 6px; box-shadow: rgba(0, 0, 0, 0.2) 0px 5px 40px; width: 100%; height: auto; aspect-ratio: 560 / 315;" data-ratio="1.7777777777777777"></iframe>

## Terraformスクリプト
こちらのTerraformは本リファレンスアーキテクチャで示す構成や考え方を理解するための **参考実装（サンプルコード）** です。  
使用方法、免責事項についてはフォルダ内のReadmeをご確認ください。

[Terraform サンプル一式をダウンロード](./terraform/contact-center-package.zip)  

<script data-goatcounter="https://ojfsi.goatcounter.com/count"
        async src="//gc.zgo.at/count.js"></script>