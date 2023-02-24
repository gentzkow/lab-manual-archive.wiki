## BibTeX

BibTex should be used according to the discretion of the PIs on the project. Regardless, the process for inline citations is as follows:

1. When drafting a paper, PIs will write inline citations as normal, e.g. "Gentzkow and Shapiro (2011)."
2. If the project is using BibTex, once a draft of the paper is complete, RAs will convert all inline citations to LyX citation fields and add a comprehensive `.bib` file.
3. If the project is not using BibTex, RAs will instead manually add references to the back of the paper.

## Plots

We use data visualization to help uncover and exhibit patterns in data and to communicate information to our audiences. Every visualization—graph, map, or image—you create should be easy to interpret and follow the guidelines in [Schwabish 2014](http://www.jstor.org/stable/43193723?seq=1#page_scan_tab_contents). 

Each plot should be exported in both PDF and PNG format. The PDF version is used in papers/slides as it is a high-quality scalable format, while the PNG version is used in the development process as it is diffable. To facilitate reproducibility, it is recommended to specify as many details (e.g., size, resolution) as possible when exporting a figure.

## Scalars

We avoid using hard-coded values in papers & slides as manually updating every cited value is error-prone and demanding in lab members' time. For this purpose, we have adapted an R function from Digital Addition (AGS, 2022):

```R
save_tex <- function(scalar_list, scalar_names = NULL, digits = 2, filename){
    tex_string <- ""
    for(x in names(scalar_list)){
      name <- x
      if (x %in% names(scalar_names)){
        name <- scalar_names[[x]]
      }

      if(is.character(scalar_list[[x]])) {
        digit_spec <- "%s"
      } else {
        digit_spec <- paste0("%.", digits, "f")
      } 

      scalar_formatted <- sprintf(digit_spec, scalar_list[[x]])
      
      new_line   <- sprintf("\\newcommand{\\%s%s}{%s}", name, scalar_formatted)
      tex_string <- sprintf("%s\n%s", tex_string, new_line)
    }
    
    # saves it as a .tex file 
    sink(file=filename)
    cat(tex_string)
    sink(NULL)
}
```

This function can be further modified to fit any numeric format required by the project (e.g., using a comma to separate thousands or limiting the number of decimal places displayed). We recommend including this function in single script that can be called by a script in any module (e.g., in a `utils.R`). An example of how to use the `save_tex` function is the following:

* In a script estimating an average treatment effect in the main dependent variable 
```R
scalars <- list(
    "MainEffect"   = results_df$ate,
    "MainEffectPval" = results_df$pval
)

save_tex(
    scalars, 
    scalar_names = NULL, 
    digits = 0,
    filename = "analysis/output/scalars/main_effect_scalars.tex"
)
```
* In the LaTeX document

```LaTeX
%% Preamble
\input{../../analysis/structural/output/scalar_file.tex}
...

%% Main text
The models suggests that the effect of the intervention was of {\MainEffect} units($p = {\MainEffectPval}$).

```

## Appendices
* [Paper Style Guide](https://github.com/gentzkow/ra-manual/wiki/Papers)
* [Autofilling Values in Papers](https://github.com/gslab-econ/ra-manual/wiki/Autofilling-Values)
