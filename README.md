# MS Statistics Writing Project Meeting Notes

## 12/17/26
_Discussion_:
* Use `citation` function in R to create citations for R packages, e.g., `citation("markovchain")`
* Will read about sequential decision theory and Markov decision processes and expand analysis/results
* Plan for weekly meetings in spring semester (pick time on MWF)
* Goal to have completed by presentations in March; final editing in April

_Goals for next meeting_:
* Copy papers from ipad into Zotero
* Continue to add comments to R code
* Write, write, write! Focus on related works section for next time.

## 11/12/26
_Discussion_:
* Two phases of the project: (1) Where they land; (2) what they do.
* Reading about decision theory and utility functions
* Have a results section with plots/simulations

_Goals for next meeting_:
* Address any leftover previous goals
* Start writing related work section

## 10/29/26
_Goals for next meeting_:
* Make sure to keep references up to date - add everything to .bib file. Include in-line references when needed ("\cite{}..."). For example, Monopoly money symbol stack exchange post, game rules. Also keep synced with Zotero library.
* Finish goals from last meeting.

## 10/1/26
_Discussion_:
* Set "human decision probabilities" as variables at the start of the code (e.g., whether player pays $50 to get out of jail).
* R package "markovchain" - has function to check if it's a valid transition matrix (irreducible, all states communicate, regular, period = 1). Also checked that all rows sum to 1.

_Goals for next meeting_:
* Add folder for code in this repo and upload code.
* Add comments to code that describes what each step does.
* Write up description of how you constructed the transition matrix and upload to repo.
* Think about how you want to organize folders in repo for writing.

## 9/17/26
_Discussion_:
* Keep the number of states at 40, but probabilities may be more complicated (accounting for doubles rule)

_Goals for next meeting_:
* Attempt to write out transition matrix
* Take some notes on readings (Zotero)
* Fill in details in Zotero library that we'll need for .bib file

## 9/3/26
- General Project Outline: Strategies for the game Monopoly
  - Compare (1) Markov Chains Approach to (2) Expected Values/Decision Theory Approach
  - Build an R Shiny app that teaches one of the approaches to win Monopoly

  Timeline/Goals:
  - Semester goal: have the literature review done and written formally by early November
  - As of 9/4/26, GitHub repo and Zotero are set up and shared
  - **Next to-dos before next meeting: literature review of Markov Chains content-wise and explore Monopoly game rules**
    
# MS Statistics Writing Project Template

This repository contains both an RMD and a Latex template for formatting a writing project required
for completion of a Masters of Science in Statistics at Montana State University.
Files include:

- abstract.tex - Your abstract.
- WPROJ.sty - Style file contains packages, formatting, new commands, and
your cover sheet information (your name, your advisor's name, your title,
date of completion, and name of current writing project coordinator).
Add any other needed packages or new commands to this file.
- coversheet.tex - Creates cover sheet for writing project document. You
will not need to edit this file.
- main_LATEX.tex - Latex file to combine individual sections to create your document.
Compile this file to produce a pdf of your entire document. Names of sections
should match names of .tex files in "body" folder
- main_RMD.tex - RMD file that contains the ability to combine individual latex sections or write code / text directly in RMD.
Compile this file to produce a pdf of your entire document. When using latex sections, names of sections should match names of .tex files in "body" folder
- references.bib - BibTeX file of your references. 
- body folder - .tex files of each section
- figures folder - all figures included in your document


## Recommendations and Resources

### Version Control
Create a GitHub repository for your writing project
and share this with your Advisor. You will need to install
[Git](https://git-scm.com/downloads) on your computer, and create a [GitHub](https://github.com/) account.
Though I recommend learning to use Git via the command line,
[Sourcetree](https://www.sourcetreeapp.com/) or [GitHub Desktop](https://desktop.github.com/)
are tools that facilitate communication between Git and GitHub.

- [How to set up Git on your computer](https://help.github.com/en/github/getting-started-with-github/set-up-git#setting-up-git)
- [General GitHub documentation](https://help.github.com/en/github)
- [Udacity's Version Control with Git free online course](https://www.udacity.com/course/version-control-with-git--ud123)

### Reference Manager
I recommend using
[Zotero](https://www.zotero.org/) to manage your references. Zotero allows you to create a group,
which means you can share your references with your Advisor and Committee.
Zotero has an addin for Chrome and other web browsers to scrape any citation
information from a website, and you can export all of your references
from Zotero into a BibTex file.

### LaTeX and BibTeX References
- [The Not So Short Introduction to LaTeX](http://mirrors.rit.edu/CTAN/info/lshort/english/lshort.pdf)
- [natbib Reference Sheet](https://gking.harvard.edu/files/natnotes2.pdf)
- [More details on using the natbib package](https://gking.harvard.edu/files/natbib2.pdf)
