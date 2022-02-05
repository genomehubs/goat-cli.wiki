# Advanced use

There are some features of `goat-cli` which may go beyond basic usage.

## `goat search` expressions

A user can pass an expression to `goat search` to filter the query before it is returned. For a list of variables and the operators you can use, run `goat search --print-expression`.

```
 Variable names in GoaT, with functional operator annotation.                                                                         
+------------------------------------------------------------------------------------------------------------------------------------+
|        Expression Name         |               Display Name               |            Operators/Keywords            | Function(s) |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|         assembly_date          |               Last updated               |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|         assembly_level         |              Assembly level              | == complete genome, chromosome, scaffold |             |
|                                |                                          |                 , contig                 |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|         assembly_span          |              Assembly span               |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|       busco_completeness       |            BUSCO completeness            |         !=, <, <=, =, ==, >, >=          |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|            c_value             |                 C value                  |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|       c_value_cell_type        |            C value cell type             | == antennae, antennal gland, blood cells |             |
|                                |                                          | , brain, buccal epithelium, coelomocytes |             |
|                                |                                          | , corneal epithelium, digestive gland, d |             |
|                                |                                          | orsal fin clip, egg, embyro, epidermis,  |             |
|                                |                                          | exopodite, fibroblasts, fin clips, germa |             |
|                                |                                          | rium, gills, haemocytes, heart cells, in |             |
|                                |                                          | dividual chromosomes, intestine, kidney  |             |
|                                |                                          | cells, legs, leukocytes, liver, lung (cu |             |
|                                |                                          | lture), mantle, midgut, muscle cells, ne |             |
|                                |                                          | , not specified, oocytes, ovaries, pancr |             |
|                                |                                          | eas, pharynx, polypide cells in suspensi |             |
|                                |                                          | on, red blood cells, retinal cells, sali |             |
|                                |                                          | vary gland, somatic cells, sperm, spleen |             |
|                                |                                          | , tentacles, testes, thymus, tissue cult |             |
|                                |                                          | ure, various, ventral hypodermal chord,  |             |
|                                |                                          |      whole body, whole body squash       |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|         c_value_method         |              C value method              | == biochemical analysis, bulk fluorometr |             |
|                                |                                          | ic assay, complete genome sequencing, fe |             |
|                                |                                          | ulgen densitometry, feulgen image analys |             |
|                                |                                          | is densitometry, flow cytometry, flow ka |             |
|                                |                                          | ryotyping, fluorescence fading analysis, |             |
|                                |                                          | gallocyanin chrom alum densitometry, me  |             |
|                                |                                          | thyl green densitometry, not specified,  |             |
|                                |                                          | static cell fluorometry, ultraviolet mic |             |
|                                |                                          |             roscopy, unknown             |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|       chromosome_number        |            Chromosome number             |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|           contig_n50           |                Contig N50                |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|          country_list          |               Country list               |                  == gb                   |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|        ebp_metric_date         |             EBP metric date              |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|            echabs92            |        EC Habitats Directive 1992        | == echabs92_annex_iib, echabs92_annex_iv |             |
|                                |                                          |          b, echabs92_annex_iva           |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|           gc_percent           |                GC percent                |         !=, <, <=, =, ==, >, >=          |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|           gene_count           |                Gene count                |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|          genome_size           |               Genome size                |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|       genome_size_draft        |            Genome size draft             |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|        genome_size_kmer        |             Genome size kmer             |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|          habreg_2017           | Conservation of Habitats and Species Reg |       == habreg-sch2, habreg-sch5        |             |
|                                |              ulations 2017               |                                          |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|         haploid_number         |              Haploid number              |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|     isb_wildlife_act_1976      |  Irish Statute Book Wildlife Act, 1976   |          == iwa-nsch3, iwa-sch5          |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|         marhabreg-2017         | Conservation of Offshore Marine Habitats |            == marhabreg-sch1             |             |
|                                |       and Species Regulations 2017       |                                          |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|  mitochondrion_assembly_span   |            mitochondrion span            |         !=, <, <=, =, ==, >, >=          |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|    mitochondrion_gc_percent    |            mitochondrion GC%             |         !=, <, <=, =, ==, >, >=          |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|             nohit              |                  No hit                  |         !=, <, <=, =, ==, >, >=          |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|     plastid_assembly_span      |               plastid span               |         !=, <, <=, =, ==, >, >=          |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|       plastid_gc_percent       |               plastid GC%                |         !=, <, <=, =, ==, >, >=          |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|             ploidy             |                  Ploidy                  |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
| protection_of_badgers_act_1992 |      Protection of Badgers Act 1992      |               == badgers92               |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|          scaffold_n50          |               Scaffold N50               |         !=, <, <=, =, ==, >, >=          |  min, max   |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|             target             |                  Target                  |         !=, <, <=, =, ==, >, >=          |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
|           waca_1981            |    Wildlife and Countryside Act 1981     |         == waca-sch1, waca-sch5          |             |
+--------------------------------+------------------------------------------+------------------------------------------+-------------+
```

Then we can use the `-e, --expression` flag to add to our queries.

For example, we can make a search query across all flowering plants for genome sizes:

`goat search -dgt Magnoliopsida`

This query returns over 12,000 results. We might only be interested in smaller genomes. Let's use an expression to filter our results:

`goat search -dgt Magnoliopsida -e"genome_size < 100000000"`

This will return all flowering plant species with genome sizes less than 100Mb. Chain commands with the `AND` keyword.

`goat search -dgkt Magnoliopsida -e"genome_size < 100000000 AND chromosome_number = 40"`

Note that `OR` is not yet supported, and there are plenty of hopefully helpful error messages should your expressions go awry.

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