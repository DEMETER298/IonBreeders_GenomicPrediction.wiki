# IonBreeders version 1.0
IonTorrentのTorrentSuite上で動作するジェノタイピングとゲノム選抜のためのプラグインです。

# 1. インストールの仕方

## プラグインのダウンロード
 
GenomicPredictionは圧縮ファイル(zip形式)で、Githubの最新のCodeページからダウンロードすることができます。  
インストールに必要なファイルは、IonBreeders_GenomicPrediction.zipです。

1. Click the **`Clone or download`** in the upper right and **`Download ZIP`** button to save a zipped archive to you local computer.
<kbd><img src="https://user-images.githubusercontent.com/40309394/66795304-3274bc00-ef3f-11e9-91c1-bc3b86d8bde4.png"/></kbd>
2. Unzip the downloaded IonBreeders_GenomicPrediction-master.zip file.


## インストール

ダウンロードしたzipファイルを指定することで、Torrentブラウザのプラグインページからインストールすることができます。

Torrentブラウザからプラグインを自動でインストールするステップを以下に示します。


1.	Torrent Browserの右上にある歯車をクリックしてください

![1](https://user-images.githubusercontent.com/40309394/54818632-14aee380-4cdd-11e9-845c-7c7d8ac95a1f.png)
  
2.	Pluginタブの中にある **`Install or Upgrade Plugin`** ボタンをクリックしてください

![2](https://user-images.githubusercontent.com/40309394/54819228-8fc4c980-4cde-11e9-92ba-1d4b64e70e64.png) 

3.	 **`Install or Upgrade Plugin`** タブ内のSelect FileをクリックしてダウンロードしたIonBreeders_GenomicPrediction-masterフォルダ内にあるIonBreeders_GenomicPrediction.zipファイルを指定し **Upload and Install**をクリックしてください。
 
![3](https://user-images.githubusercontent.com/40309394/54819317-e29e8100-4cde-11e9-91a8-3873b1263a93.png)



# 2. プラグインマニュアル
## 2-3 GENOMIC SELECTION プラグイン
### 2-3-1 機能
(1)	欠測率の高いマーカーや低頻度アリルを除き、欠測値には平均値を代入します。

(2)	トレーニング集団の表現型と遺伝子型からGSモデルを構築し、遺伝子型からgenetic valueを予測します。

2-3-2 入力ファイル
トレーニング集団と表現型を予測したいターゲットサンプルの遺伝子型を以下の形式(.csv)で入力します:

![image](https://user-images.githubusercontent.com/40309394/54862816-71fd7000-4d83-11e9-984d-ea21514f11e7.png)AA/AB/BB 形式 (IMPUTATIONプラグインの出力ファイル)   
  
![image](https://user-images.githubusercontent.com/40309394/54862819-7aee4180-4d83-11e9-938d-cd5c589c781f.png)A/B/H 形式 
      

トレーニング集団の表現型値を以下の形式(.csv)で入力します:
 
![image](https://user-images.githubusercontent.com/40309394/54862840-dae4e800-4d83-11e9-993a-5d2cd9487b20.png)



3.	実行

(1)	プラグインのリストから IonBreeders_GenomicSelection をクリックします。

(2)	以下の解析画面の各項目の条件を設定します。

![19](https://user-images.githubusercontent.com/40309394/54862789-0c10e880-4d83-11e9-936f-5eef2a78a383.png)

* `Add text at the beginning of the sample name`: サンプル番号の前に付加するサンプル名を入力してください (RIL-と入力した場合、　1 -> RIL-1となります。)	

* `Upper limit of fraction of missing data per marker`:  欠測率がX以上のマーカーを除きます。0から1の値を入力してください。デフォルト値は0.2です。

* `Lower limit of minor allele frequency per marker`: アリル頻度がx以下のマーカーを除きます。0から1の値を入力してください。デフォルト値は0です。

* `Phenotype`:  `Available Phenotypes` から予測したい表現型を選択してください。	

**GS Method:**

使用用する手法を以下の5つから選択してください。(各手法については下記説明をご覧ください).

* `Genotype input format`: 遺伝子型の入力形式を A/B/H もしくは AA/AB/BBから選んでください。デフォルトは AA/AB/BB（IMPUTATIONの出力形式）です。

* `Training data (genotype)`: トレーニング用の遺伝子型ファイルを入力してください (CSV形式)。

* `Training data (phenotype)`: トレーニング用の表現型ファイルを入力してください (CSV形式)。		

* `Genotype data for prediction`: 予測に用いる遺伝子型ファイルを入力してください (CSV形式)。	

* `Add text at the beginning of the output file name`: 出力ファイル名を入力してください。

(3)	出力
実行が完了すると、以下の項目が画面に出力されます。

![20](https://user-images.githubusercontent.com/40309394/54862758-b2a8b980-4d82-11e9-8ba1-0bad5a15b6b6.png)
 
`input files`　：入力したファイルが表示されます。

`training_genotype.csv`: 入力したトレーニングデータ（遺伝子型）ファイル

`phenotype_training.csv`: 入力したトレーニングデータ（表現型）ファイル

`target_genotype.csv`: 入力した予測用の遺伝子型ファイル

`Training data (phenotype, tab-delimited)`: トレーニングに使用した表現型ファイル

[Results] 

`rice_rootpheno_1_out.csv`: 出力された予測値 (CSV形式).
 
![image](https://user-images.githubusercontent.com/40309394/54862745-77a68600-4d82-11e9-90a3-5431d575dfbf.png)　rice_rootpheno_1_out.csvの内容(例)

**GSの各手法について**

`RR-BLUP`:
全てのマーカーに小さな効果(相加効果)があると仮定。多数の遺伝子が関わっている形質であると想定される場合に利用することをお薦めします。

`RKHS`:
優性効果やエピスタシスなどの予測に強い。多数の遺伝子が関わっており、相加効果以外が効いている形質であると想定される場合に利用することをお薦めします。


`LASSO`: 大量のマーカーの中でも少数のマーカーにのみ効果があると仮定。多数のマーカーがあるが少数の遺伝子が関わると想定される場合に利用することをお薦めします。


`LM`: 少数のマーカーにのみ効果があると仮定。すでに遺伝子が既知であり、その遺伝子が効果の大半の場合に利用することをお薦めします。


`LM with Interaction`:
少数のマーカーにのみ効果があると仮定。すでに遺伝子が既知であり、その遺伝子が効果の大半で相互作用があると想定される場合に利用することをお薦めします。





# バージョン情報
Version 1.0


# 問い合わせ先
小木曽映里　博士(理学)  

demeter@affrc.go.jp 

305-8518 茨城県つくば市観音台2-1-2 

農業・食品産業技術総合研究機構次世代作物開発研究センター



# 使用許諾
IonBreedersソフトウェアの利用は、非商用に限ります。
1. 研究目的での使用は無料で利用可能です。
2. IonBreedersの著作権は国立研究開発法人農業・食品産業技術総合研究機構(NARO)に帰属します。
3. 利用者は、本ソフトウェアを商用以外の目的で改変できるものとします。
4. 改変したソフトウェアは Web サイト等、公衆が視認できる媒体にて公開するものとします。
5. 改変したソフトウェアの改変部分に関しては、改変した利用者がその該当部分の著作権を保持します。該当箇所が分かるよう、ソースコードにその旨を記載することとします。
6. IonBreedersの販売、貸与、ライセンスの再利用、事業目的などへの利用はできません。商業利用のためには商業利用の許可が必要です。
7. NAROは、IonBreedersのダウンロードおよび使用によって直接的または間接的に引き起こされた、または引き起こされたと考えられるいかなる損害または損失についても責任を負いません。
8. IonBreedersは変更または事前通知なしに配布が取り消される可能性があります。IonBreedersを使用して得られた結果が学術誌等に使用されている場合は、IonBreedersの論文を引用してください。


（C）2019年 国立研究開発法人農業・食品産業技術総合研究機構(NARO)が著作権を有しています

# こちらを引用してください
Ogiso-Tanaka E, Yabe S and Tanaka T (2019)

**IonBreeders: semi-automated bioinformatics plugins toward genomics-assisted breeding.**
