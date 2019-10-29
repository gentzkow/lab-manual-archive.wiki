LyX instructions for scalar export method.

1. Go to Document -> Settings -> LaTeX Preamble and enter:

```
\input{scalars}
```

2. In `scalars.tex`, enter:
```
\newcommand{\scalarmath}{value}
\newcommand{\scalartext}{\textnormal{value}}
```

3. Use `\scalarmath` to display the value in math mode. Use `\scalartext` to display the value in text mode.

LaTeX instructions for scalar export method.

1. In the document preamble, enter:

```
\input{scalars}
```

2. In `scalars.tex`, enter:
```
\newcommand{\scalarmath}{value}
\newcommand{\scalartext}{\textnormal{value}}
```

3. Use `\scalarmath` to display the value in math mode. Use `\scalartext` to display the value in text mode.

No hard-coded values

Export figures with specifications

Within the lyx files: (i) I really like the system of using yellow lyx comments for comments between coauthors to be resolved and deleted, and red latex comments for fact-checking, which never get deleted. 
