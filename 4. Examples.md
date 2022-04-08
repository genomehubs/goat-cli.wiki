If you learn by example, this might be a good place to have a look at a few examples. We will concentrate our attention on flowering plants (Magnoliopsida), because I like plants. But you can follow with any taxon you want!

Let's do the simplest search we can.

```bash
goat search -t Magnoliopsida
```

This returns a TSV with a single row with ancestral estimates of some variables including stuff about assembly level and span, chromosome numbers, etc. GoaT currently works by averaging values up and down the tree of life, so we can get an estimate of any variable, at any node (given sufficient data at the tips of the tree of life; the species). But, perhaps we are not so interested in the ancestor of all flowering plants, we are interesting in living species.

One of the most powerful flags in `goat` is `-d, or --descendents` flag. If we set this, we get information about all the nodes that are contained within flowering plants. Let's do it.

```bash
goat search -dt Magnoliopsida
```

There are a few things to say now. First you will notice this:

```bash
[-]     For search query Magnoliopsida, size specified (50) was less than the number of results returned, (9918).
```

So we returned ~10,000 results. But there are over 400,000 species of flowering plants that have been described. Why this discrepancy? Let's address one problem at a time. Luckily we have a `--size` parameter so we can crank up the number of values we return:

```bash
goat search -dt Magnoliopsida --size 10000
```

And now the warning should disappear, and you'll have to wait longer for those results to appear (poor GoaT is doing more work).

Secondly, the discrepancy we observe is due to the fact that dy default we should get direct values (for at least one of the columns we specified). For an ancestral node like Magnoliopsida, it's not possible to get a direct estimate for this node, so we infer values.

If we want indirect values (also useful for estimating numbers of species in a clade), we pass the `-i` flag. If we want to return only species, we must specify this, otherwise we get *all* node ranks (genera, families...). So to tie this together:

```bash
goat search -dit Magnoliopsida --tax-rank species --size 50000
```

Notice I've also ratcheted up the size flag, as this search returns over 170,000 results. Currently it's not possible to return *everything*. This would cause heavy load on our servers, and also it's rarely useful in practice. So you're limited to 50,000 results being returned. Usually we'll want to filter results, whether this is in the column variables we are returning, or filtering further by some operation on those variables.

Combine flags to query multiple variables at once. I'm pretty interested in plant organellar genomes at the moment, so I'm going to search for these.

```bash
# -m == mitochondrial genome length/gc content
# -p == plastid genome length/gc content
goat search -dmpt Magnoliopsida
# this search is equivalent to
goat search -dt Magnoliopsida -v "mitochondrion_assembly_span, mitochondrion_gc_percent, plastid_assembly_span, plastid_gc_percent"
# so you can use the -v flag to pass the variables
# you want to display too
#
# see all your options for variables here:
goat search --print-expression
```

But actually, for now, I am only interested in plant mitochondrial genome metadata. What's the range of plant mitochondrial genome sizes out there? Here I'm using the `-v` flag because I don't want to also include mitochondrial GC%, which we would return if we ran with the flag `-m`.

```
goat search -dt Magnoliopsida -v "mitochondrion_assembly_span" --size 200
```

I can already see a pretty wide variation. Let's filter this to look at genomes greater than 1Mb!

```bash
goat search -dt Magnoliopsida -v "mitochondrion_assembly_span" -e "mitochondrion_assembly_span > 1000000"
```

Only 7 species so far huh.

I hope that gives a broad overview of the kinds of things you can do with `goat`.