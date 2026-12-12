# Marks of the Aurignacian: sign repertoires on mobile objects from Germany and France

2026-12-11

``` r
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ✔ purrr     1.2.2     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
signbase <- read_csv("https://ndownloader.figshare.com/files/24118688", show_col_types = FALSE)
theme_set(theme_minimal(base_size = 13) +
            theme(plot.title = element_text(face = "bold"), legend.position = "top"))
```

## Introduction

The Aurignacian, about 43,000–33,000 years ago, is the first Upper
Palaeolithic technocomplex to spread across most of Europe. Its
best-known objects come from Hohle Fels and Geissenklösterle, two caves
in the Lone Valley of the Swabian Jura, where ivory figurines and flutes
were found in well-dated layers (Higham et al., 2012). The Hohle Fels
female figurine, carved from mammoth ivory, is at least 35,000 years old
(Conard, 2009).

Most Aurignacian marks, however, are not figurative. They are notches,
lines, dots and crosses on tools, ornaments and stone blocks. Repeated
sequences of such marks have been read as possible notational or
information-storage devices (McPherron et al., 2022). If they were
shared conventions, their repertoires might differ between regions, as
personal ornaments do (Vanhaeren & d’Errico, 2006). Using SignBase
(Dutkiewicz et al., 2020), I ask whether sign repertoires differ between
Germany and France.

## Methods

SignBase v1.0 (Bentz et al., 2020) records 531 Aurignacian mobile
objects from 65 sites in 13 countries, with 31 binary columns for the
presence of each sign type. Germany (n = 264) and France (n = 148)
provide most records, so I restricted the analysis to these two
countries and removed duplicate records. I calculated the proportion of
objects carrying each sign type in each country and counted the objects
from each site.

``` r
# Focus on the two best-documented countries and remove duplicate records
signs_focus <- signbase |>
  filter(country %in% c("Germany", "France"))  |>
  distinct(site_name, object_type, .keep_all = TRUE)

sign_freq <- signs_focus |>
  pivot_longer(line:other, names_to = "sign", values_to = "present") |>
  summarise(prop = mean(present, na.rm = TRUE),
            n_present = sum(present, na.rm = TRUE), .by = c(country, sign))

top10 <- sign_freq |>
  summarise(n = sum(n_present), .by = sign) |>
  slice_max(n, n = 10, with_ties = FALSE) |>
  pull(sign)

site_counts <- signs_focus |>
  count(country, site_name) |>
  mutate(share = n / sum(n), .by = country)

top_site <- site_counts |>
  slice_max(n, n = 1, by = country, with_ties = FALSE)
top_de <- filter(top_site, country == "Germany")
top_fr <- filter(top_site, country == "France")
```

## Results

The analysed sample contains 108 objects (46 German, 62 French). The
most frequent sign type is *notch* in Germany and *notch* in France. The
German objects come from 9 sites and the French objects from 21.
<a href="#fig-sites" class="quarto-xref">Figure 1</a> shows how the
common sign types are spread across these sites.

``` r
site_signs <- signs_focus |>
  pivot_longer(all_of(top10), names_to = "sign", values_to = "present") |>
  summarise(n = sum(present, na.rm = TRUE), .by = c(country, site_name, sign)) |>
  filter(n > 0) |>
  left_join(select(site_counts, site_name, n_site = n), by = "site_name")

site_signs |>
  ggplot(aes(factor(sign, levels = top10), fct_reorder(site_name, n_site),
             size = n)) +
  geom_point() +
  facet_grid(rows = vars(country), scales = "free_y", space = "free_y") +
  scale_size_area(max_size = 8) +
  labs(title = "Sign types by site", x = NULL, y = NULL, size = "Objects") +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))
```

<div id="fig-sites">

![](readme_files/figure-commonmark/fig-sites-1.png)

Figure 1: Number of objects at each site carrying each of the ten most
common sign types. Sites are ordered by their total number of analysed
objects; sites with none of these sign types are not shown.

</div>

## Discussion

These patterns should be read cautiously. Vogelherd alone supplies 30%
of the German objects, and Castanet supplies 13% of the French ones, so
a national difference may reflect the excavation and preservation
history of a few sites. Objects from the same layer are not independent,
so sites rather than objects are the better unit of comparison.

## Conclusion

In this sample, Germany and France share their common sign types and
differ only in rare ones. Notches and lines are the two most frequent
signs in both countries. Notches appear on 57% of German objects and 45%
of French objects, and lines on 35% and 35%. The contrasts are in signs
found on fewer than ten objects: oblique lines occur on 15% of German
objects but 2% of French ones, and vulva signs appear only in France, on
8% of French objects. Three sites (Vogelherd, Hohle Fels, and
Geissenklösterle) supply 80% of the German objects, so these few
rare-sign contrasts do not yet show separate regional traditions.

## References

Bentz, C., Dutkiewicz, E., Russo, G., & Lee, S. (2020). *SignBase main
data file* \[Data set\]. figshare.
https://doi.org/10.6084/m9.figshare.12000018.v1

Conard, N. J. (2009). A female figurine from the basal Aurignacian of
Hohle Fels Cave in southwestern Germany. *Science*, 459(7244), 248–252.

Dutkiewicz, E., Russo, G., Lee, S., & Bentz, C. (2020). SignBase, a
collection of geometric signs on mobile objects in the Paleolithic.
*Scientific Data*, 7, 364. https://doi.org/10.1038/s41597-020-00704-x

Higham, T., Basell, L., Jacobi, R., Wood, R., Bronk Ramsey, C., &
Conard, N. J. (2012). Testing models for the beginnings of the
Aurignacian and the advent of figurative art and music: The radiocarbon
chronology of Geißenklösterle. *Journal of Human Evolution*, 62(6),
664–676.

McPherron, S. P., Archer, W., Otárola-Castillo, E. R., Torquato, M. G.,
& Keevil, T. L. (2022). Machine learning, bootstrapping, null models,
and why we are still not 100% sure which bone surface modifications were
made by crocodiles. *Journal of Human Evolution*, 164, 103071.

Vanhaeren, M., & d’Errico, F. (2006). Aurignacian ethno-linguistic
geography of Europe revealed by personal ornaments. *Journal of
Archaeological Science*, 33(8), 1105–1128.

## Poison Hunt

By using AI skills, we were able to find several errors in the code and
written body of the paper. One of the major errors we found was there
was a bug in the code that filtered out data, greatly reducing the
amount of data available to be analyzed and changing the results and
possible interpretations of the dataset. Another major issues in the
paper was that there was a ghost citation, meaning a citation that does
not aid in verifying claims made in the body of the paper, was placed in
the introduction of the text. This citation was for a paper about bone
surface modifications, while the text considered Aurignacian marks. In
the body of the text, the AI agent found that there was a factual
problem, in which the valley where a site was located was incorrect.
Finally, the skilled agent found an error in the reference list, in
which the reference mis-attributed the particular paper to Science when
the paper in question was published in Nature.

## Error Rates in Selected Papers

report on your use of Paperdoctor to analyse errors in three published
papers (one retracted, one highly cited, and one central to your
dissertation research). Compare the error counts and types for the three
papers, and share your observations about false positives from
Paperdoctor.

After having some problems with the more in-depth models, I used a flash
model with Paperdoctor to check the error rates of three papers: one
that has been retracted, one that has regional significance for my
research, and one that is widely cited. For the paper that has been
retracted,Natawidjaja et al. 2022, Paperdoctor identified 15 claims,
with two validated by pre-existing literature. Most of the problems
listed by PaperDoctor are those associated with the retraction notice,
so I’m not sure if this is a fair test. In contrast, the paper that has
regional significance (Pagán-Jiménez et al. 2015) has 12 claims, five of
which were validated by the prior research. Overall, PaperDoctor notes
that this paper is validated and doesn’t flag any claims as erroneous.
Lastly, the highly cited paper (Porter et al. 2017) had 11 claims
extracted by the AI agent, three of which were validated by the agent.
This is actually less than the regional paper. Much like the regional
paper, PaperDoctor did not flag any of these claims as erroneous. Though
all three papers had a similarly low number of claims, which is likely
due to the flash model used, the number validated seems to generally be
a good test of the paper’s validity. It seems that the more claims that
can be validated, the higher the paper’s validity.

## Reflection

This lab illustrated the applicability of AI agents for reviewing
academic work. Overall, the skills caught errors in the consistency of
spelling and grammar, factual errors, coding mistakes, and reference
list mix-ups. For instance, in the Aurignacian paper example, the skills
caught citation errors (both in the reference list and in the body of
the paper) and coding errors that impacted the results and conclusions
of the paper. In particular, the coding error, which in this instance
was a piece of code that did not work as expected by the authors, seems
like an error that would be extremely easy to miss. While the output may
differ from what one would expect, the code itself was correct, and
wouldn’t necessarily throw an error message.

However, the skills were not perfect. While they seemed adept at
catching factual errors, coding problems, and issues verifiable by
Google search, I am curious if it would be able to differentiate between
meaningful claims. By meaningful claims, I mean those that add to the
existing literature, scholarly discussion, or body of knowledge about
the topic.I’m not sure if the AI agent could make judgements about the
validity of interpretations or the way in which work actually makes a
meaningful contribution to specific bodies of research.

Overall, I think that I would trust the AI agents to check code, debug
code, fact check, and cross reference references and in-text citations.
However, I think the output strongly depends on the model used (as we
saw with Claude versus the free OpenCode models). I would personally
feel uneasy not checking the output of any AI work, because it can make
mistakes. I think it is best to check the work in order to verify claims
or outputs made by the AI in one’s name. I think that checking the
agent’s work may take just as long as producing one’s own work.
Therefore, I think that using these agents may be a good method for
double-checking one’s completed work in order to catch mistakes and
errors; but may not be conducive to aid in the creation of written
analyses. If one just uses the AI to check work, it would be easier to
catch one’s own mistakes as well as problems with the AI (as you know
your own work reasonably well).

For my final project, I may use AI agents to double-check and debug
code, and check my references. This would create additional checks on
the code and references while balancing the time - and token -
commitment of using AI agents. Personally, I tend to try and minimize
the use of AI in my work. I find that I learn best when I walk through
each step in the research process myself. However, I see the usefulness
and validity in using AI agents as a method of catching errors that may
cause problems in data analysis and sharing.
