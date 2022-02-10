# Advanced use

There are some features of `goat-cli` which may go beyond basic usage.

## `goat search` expressions

A user can pass an expression to `goat search` to filter the query before it is returned. For a list of variables and the operators you can use, run `goat search --print-expression`.

```
Variable names in GoaT, with functional operator annotation.
+----------------------------------------------------------------------------------------------------------------+
|        Expression Name         |          Display Name          |       Operators/Keywords       | Function(s) |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|         assembly_date          |          Last updated          |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|         assembly_level         |         Assembly level         | == complete genome, chromosome |             |
|                                |                                |       , scaffold, contig       |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|         assembly_span          |         Assembly span          |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|           bioproject           |           Bioproject           |                                |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|           biosample            |           Biosample            |                                |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|       busco_completeness       |       BUSCO completeness       |    !=, <, <=, =, ==, >, >=     |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|         busco_lineage          |          BUSCO string          |                                |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|            c_value             |            C value             |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|       c_value_cell_type        |       C value cell type        | == antennae, antennal gland, b |             |
|                                |                                | lood cells, brain, buccal epit |             |
|                                |                                | helium, coelomocytes, corneal  |             |
|                                |                                | epithelium, digestive gland, d |             |
|                                |                                | orsal fin clip, egg, embyro, e |             |
|                                |                                | pidermis, exopodite, fibroblas |             |
|                                |                                | ts, fin clips, germarium, gill |             |
|                                |                                | s, haemocytes, heart cells, in |             |
|                                |                                | dividual chromosomes, intestin |             |
|                                |                                | e, kidney cells, legs, leukocy |             |
|                                |                                | tes, liver, lung (culture), ma |             |
|                                |                                | ntle, midgut, muscle cells, ne |             |
|                                |                                | , not specified, oocytes, ovar |             |
|                                |                                | ies, pancreas, pharynx, polypi |             |
|                                |                                | de cells in suspension, red bl |             |
|                                |                                | ood cells, retinal cells, sali |             |
|                                |                                | vary gland, somatic cells, spe |             |
|                                |                                | rm, spleen, tentacles, testes, |             |
|                                |                                | thymus, tissue culture, vario  |             |
|                                |                                | us, ventral hypodermal chord,  |             |
|                                |                                | whole body, whole body squash  |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|         c_value_method         |         C value method         | == biochemical analysis, bulk  |             |
|                                |                                | fluorometric assay, complete g |             |
|                                |                                | enome sequencing, feulgen dens |             |
|                                |                                | itometry, feulgen image analys |             |
|                                |                                | is densitometry, flow cytometr |             |
|                                |                                | y, flow karyotyping, fluoresce |             |
|                                |                                | nce fading analysis, gallocyan |             |
|                                |                                | in chrom alum densitometry, me |             |
|                                |                                | thyl green densitometry, not s |             |
|                                |                                | pecified, static cell fluorome |             |
|                                |                                | try, ultraviolet microscopy, u |             |
|                                |                                |             nknown             |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|       chromosome_number        |       Chromosome number        |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|           contig_n50           |           Contig N50           |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|          country_list          |          Country list          |             == gb              |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|        ebp_metric_date         |        EBP metric date         |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|            echabs92            |   EC Habitats Directive 1992   | == echabs92_annex_iib, echabs9 |             |
|                                |                                | 2_annex_ivb, echabs92_annex_iv |             |
|                                |                                |               a                |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|     family_representative      |     family_representative      |             == cbp             |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|           gc_percent           |           GC percent           |    !=, <, <=, =, ==, >, >=     |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|           gene_count           |           Gene count           |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|          genome_size           |          Genome size           |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|       genome_size_draft        |       Genome size draft        |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|        genome_size_kmer        |        Genome size kmer        |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|          habreg_2017           | Conservation of Habitats and S |  == habreg-sch2, habreg-sch5   |             |
|                                |    pecies Regulations 2017     |                                |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|         haploid_number         |         Haploid number         |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|          in_progress           |          in_progress           |            == dtol             |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|           insdc_open           |           insdc_open           |            == dtol             |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|        insdc_submitted         |        insdc_submitted         |            == dtol             |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|     isb_wildlife_act_1976      | Irish Statute Book Wildlife Ac |     == iwa-nsch3, iwa-sch5     |             |
|                                |            t, 1976             |                                |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|           long_list            |           long_list            |             == asg             |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|         marhabreg-2017         | Conservation of Offshore Marin |       == marhabreg-sch1        |             |
|                                | e Habitats and Species Regulat |                                |             |
|                                |           ions 2017            |                                |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|  mitochondrion_assembly_span   |       mitochondrion span       |    !=, <, <=, =, ==, >, >=     |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|    mitochondrion_gc_percent    |       mitochondrion GC%        |    !=, <, <=, =, ==, >, >=     |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|           n_percent            |           N percent            |    !=, <, <=, =, ==, >, >=     |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|             nohit              |             No hit             |    !=, <, <=, =, ==, >, >=     |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|         other_priority         |         other_priority         |             == cbp             |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|     plastid_assembly_span      |          plastid span          |    !=, <, <=, =, ==, >, >=     |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|       plastid_gc_percent       |          plastid GC%           |    !=, <, <=, =, ==, >, >=     |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|             ploidy             |             Ploidy             |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
| protection_of_badgers_act_1992 | Protection of Badgers Act 1992 |          == badgers92          |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|           published            |           published            |            == dtol             |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|        sample_acquired         |        sample_acquired         |            == dtol             |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|        sample_collected        |        sample_collected        |            == dtol             |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|      sample_collected_by       |      sample_collected_by       | == mba, nhm, rbge, kew, san, o |             |
|                                |                                |               xf               |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|           sample_sex           |           Sample sex           |                                |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|          scaffold_n50          |          Scaffold N50          |    !=, <, <=, =, ==, >, >=     |  min, max   |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|       sequencing_status        |       sequencing_status        | == published, insdc_open, insd |             |
|                                |                                | c_submitted, in_progress, samp |             |
|                                |                                | le_acquired, sample_collected  |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|       sex_determination        |       Sex Determination        |                                |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|             target             |             Target             |    !=, <, <=, =, ==, >, >=     |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
|           waca_1981            | Wildlife and Countryside Act 1 |    == waca-sch1, waca-sch5     |             |
|                                |              981               |                                |             |
+--------------------------------+--------------------------------+--------------------------------+-------------+
```

Then we can use the `-e, --expression` flag to add to our queries.

For example, we can make a search query across all flowering plants for genome sizes:

`goat search -dgt Magnoliopsida`

This query returns over 12,000 results. We might only be interested in smaller genomes. Let's use an expression to filter our results:

`goat search -dgt Magnoliopsida -e"genome_size < 100000000"`

This will return all flowering plant species with genome sizes less than 100Mb. Chain commands with the `AND` keyword.

`goat search -dgkt Magnoliopsida -e"genome_size < 100000000 AND chromosome_number = 40"`

`OR` expressions can only be used in categorical variables, and are expressed using comma syntax:

`goat search -dt 2759 -e'waca_1981 == waca-sch1, waca-sch5'`

This will return results for both of those variable levels. If you want one, but want to exlude the other:

`goat search -dt 2759 -e'waca_1981 == waca-sch1, !waca-sch5'`

Use the exclamation mark operator before a category. Note (in BASH anyway) you will have to use single quotes, using double quotes may result in an error, as the exclamation mark is a reserved character.

## Querying `goat search` with multiple species

Multiple species can be specified on the command line using a comma separated list to the `-t` flag. For example:

`goat search -t "Arabidopsis thaliana, Zea mays, Anagallis arvensis"`

Multiple species can also be specified in a separate file, with one taxon per line. The maximum file size limit is 500 taxa.

```
Arabidopsis thaliana
Zea mays
Anagallis arvensis
...
```

## `goat search` variable control

A user can control the variables selected more tightly with the `-v, --variables` flag. For example if you want only assembly span data and nothing else, you must specify it here. If you run:

`goat search -dat Magnoliopsida`

This returns:

```
[-]     For search query Magnoliopsida, size specified (50) was less than the number of results returned, (1414).
taxon_id        taxon_rank      scientific_name assembly_level  assembly_span
74524   species Trifolium occidentale   Chromosome      500542700
3847    species Glycine max     Chromosome      990037049
3827    species Cicer arietinum Chromosome      511683526
...
```

Whereas `goat search -dt Magnoliopsida -v"assembly_span"` will not also return assembly level:

```
[-]     For search query Magnoliopsida, size specified (50) was less than the number of results returned, (1216).
taxon_id        taxon_rank      scientific_name assembly_span
74524   species Trifolium occidentale   500542700
3847    species Glycine max     990037049
3827    species Cicer arietinum 511683526
304102  forma   Medicago truncatula f. tricycla 419412056
```