Other candidate ontologies
* `:old_locus_tag`
* 新しいネームスペースはpurl.jpにして転送するか?

human の NCBI Gene ID を含むリソース
* NCBI Gene
* HUGO
* UniProt
* GTEx
* RefEx
* COXPRESdb

## gene_info
* ftp://ftp.ncbi.nlm.nih.gov/gene/DATA/gene_info.gz
* ftp://ftp.ncbi.nlm.nih.gov/gene/DATA/GENE_INFO/All_Data.gene_info.gz も同じ. 

正しくパースするためには、各カラムに出現する特殊文字を把握する必要がある。
```
$ ct gene_info.2023-05-30.special_chars
decimal   -         |        \       '       "   "'  count in each field
44950721  0         0        0       0       0   0   [0] tax_id
44950721  0         0        0       0       0   0   [1] GeneID
115240    0         1        3       298     0   0   [2] Symbol
0         25329887  0        0       3       0   0   [3] LocusTag
352       37442472  428243   19071   591     0   0   [4] Synonyms
0         36899176  439198   0       0       0   0   [5] dbXrefs
14851797  8719696   1236     0       0       0   0   [6] chromosome
9         44743755  71783    0       0       0   0   [7] map_location
51        7522      172      27      173452  57  1   [8] description
0         0         0        0       0       0   0   [9] type_of_gene
0         44569891  0        0       1       0   0   [10] Symbol_from_nomenclature_authority
7         44577798  0        0       859     0   0   [11] Full_name_from_nomenclature_authority
0         44569891  0        0       0       0   0   [12] Nomenclature_status
33        11145861  2592672  128531  184833  2   0   [13] Other_designations
44950721  0         0        0       0       0   0   [14] Modification_date
0         44819899  4245     0       0       0   0   [15] Feature_type
44950721                                             genes in total
```
* chromosome, map については、複数の可能性がある? どういう生物か?
  * 複数あるなら、分解して、各々を目的語としてぶら下げないといけない.
  * パターンがいろいろある. とりあえず分解せずそのままでもいいのではないか.

パースにはけっこう時間がかかる.
* 10万行/秒
* 600万行/分
* 全体:5分以上

毎日更新される
* 日本時間の10-13時くらい（午後にファイル見ると、新しくなっているはず）
* ダウンロードに1分、解凍に0.5分、変換に6.7分 (→15GB)、ロードに20.5分 (423Mトリプル) なので、30分もあれば更新できるはず
* All_Data.gene_info の内容も同じだが、タイムスタンプが遅い (4分くらい)
* Homo_sapiens.gene_info のタイムスタンプは、さらに遅い (1分半くらい)

2022-09-30
* 解凍後 5.3GB
* 39,972,773 行 (約4千万行)
* 各行が, ユニークな1遺伝子に対応 (ヘッダー行1行あり)
  * 16カラムからなる (計 100-200文字くらい)
* ちなみに第1カラムのtax_idに対して以下のようなフィルターをかけると, Homo_sapiens.gene_info と全く同じになる.
  * 9606 (ヒト)
  * 63221 (ネアンデルタール人)
  * 741158 (デニソワ人)

### Homo_sapiens.gene_info
* ftp://ftp.ncbi.nlm.nih.gov/gene/DATA/GENE_INFO/Mammalia/Homo_sapiens.gene_info.gz

2022-09-30
* 解凍後 17MB
* 81,492 行
  * 9606 (ヒト) : 81,418 行
  * 63221 (ネアンデルタール人) : 37 行
  * 741158 (デニソワ人) : 36 行

### locus_tagについて
[/locus_tag qualifier の記載法](https://www.ddbj.nig.ac.jp/ddbj/locus_tag.html)（DDBJ）
* 2005年以降、locus_tagの形式がfixされた. 
  * locus_tag prefix は3-12文字の英数字 (最初の1文字目は英字).
  * 一般的に, ゲノム上での出現順序になると期待されるが, 更新などによって乱れることもあり得る.

## gene_ortholog
2022-05-11
* 3カラム目のrelationshipは全てOrtholog

## gene2go

  * ftp://ftp.ncbi.nlm.nih.gov/gene/DATA/gene2go.gz

gene2go (simple version):
```
$ gunzip gene2go.gz
$ cat gene2go | grep -P '^9606' | ./gene2go.pl > gene2go.human.ttl
```

```
@prefix : <http://purl.org/net/orthordf/hOP/ontology#> .
@prefix ncbigene: <http://identifiers.org/ncbigene/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .

ncbigene:1 :hasGO obo:GO_0005576, obo:GO_0005615, obo:GO_0031093, obo:GO_0034774, obo:GO_0062023, obo:GO_0070062, obo:GO_0072562, obo:GO_1904813 .

```

gene2go (full version):
```
$ gunzip gene2go.gz
$ ./gene2go.pl gene2go > gene2go.ttl
```

Part of Turtle file:
```
@prefix ncbigene: <http://identifiers.org/ncbigene/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix pmid: <http://identifiers.org/pubmed/> .
@prefix taxid: <http://identifiers.org/taxonomy/> .
@prefix : <http://purl.org/orthordf/ontology#> .

...

ncbigene:10 :hasGOAnnotation
    [
        :hasGO obo:GO_0004060 ;
        :category :Function ;
        :evidence :IBA ;
        :qualifier :enables ;
        rdfs:label "arylamine N-acetyltransferase activity" ;
        dct:references pmid:21873635
    ],
    [
        :hasGO obo:GO_0004060 ;
        :category :Function ;
        :evidence :TAS ;
        :qualifier :enables ;
        rdfs:label "arylamine N-acetyltransferase activity" ;
        dct:references :NA
    ],
    [
        :hasGO obo:GO_0005515 ;
        :category :Function ;
        :evidence :IPI ;
        :qualifier :enables ;
        rdfs:label "protein binding" ;
        dct:references pmid:25640309, pmid:32296183
    ],
    [
        :hasGO obo:GO_0005829 ;
        :category :Component ;
        :evidence :TAS ;
        :qualifier :located_in ;
        rdfs:label "cytosol" ;
        dct:references :NA
    ],
    [
        :hasGO obo:GO_0006805 ;
        :category :Process ;
        :evidence :TAS ;
        :qualifier :involved_in ;
        rdfs:label "xenobiotic metabolic process" ;
        dct:references :NA
    ];
    :gene2go obo:GO_0004060, obo:GO_0005515, obo:GO_0005829, obo:GO_0006805 ;
    :taxid taxid:9606 .

ncbigene:12 :hasGOAnnotation
    [
        :hasGO obo:GO_0003677 ;
        :category :Function ;
        :evidence :TAS ;
        :qualifier :enables ;
        rdfs:label "DNA binding" ;
        dct:references pmid:14668352
    ],
    [
...
    [
        :hasGO obo:GO_0045540 ;
        :category :Process ;
        :evidence :IDA ;
        :qualifierNOT :involved_in ;
        rdfs:label "regulation of cholesterol biosynthetic process" ;
        dct:references pmid:21810484
    ],
...
```
