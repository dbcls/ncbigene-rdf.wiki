* ontologyをpurlから転送するか?

Todo
* `in taxon`

Other candidate ontologies
* `:old_locus_tag`

gene_infoのパースには5分以上かかる.
* 1秒 10万行
* 1分 600万行
* 5分 3千万行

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
