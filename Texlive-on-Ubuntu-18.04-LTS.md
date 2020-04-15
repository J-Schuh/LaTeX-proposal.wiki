## Update the _**Proposal**_ class
the proposal class shipped with the Texlive package is outdated (2016, version 1.5). I did not really figure out to use the github version by configuring the path environment. Therefore, I did it manually:

* Git clone or download the latest version of the Latex-proposal repository
* Go to the path of the Texlive folder, and then go to the folder of the "proposal" package. For me, it is something like: /usr/share/texlive/texmf-dist/tex/latex/proposal
* Replace all the relevant files from the Github repository: for example, the whole "base" and "dfg" folders, if needed, also the "eu" folder 

## issue with the ed.sty
As explained [here](https://github.com/KWARC/LaTeX-proposal/issues/40), the file cannot compile due to a "ed.sty" error.
Go to this [link](https://gl.kwarc.info/kwarc/macros/tree/master/ed) and download all the files. Replace the local package of "ed" of your Miktek, should be under the subfolder like this "/texmf/tex/latex/ed".

##update your texlive database

> sudo texhash

you need to update the texlive database so the new files can be found.

## issue with the biblatex
Somehow, I also encounter the issue that the Miktex use the "biber" instead of "bibtex" by default. I did not find an elegant way to change it.

Here is a manual fix:
* open the "proposal.sty" file under your local Tex (e.g. /usr/share/texlive/texmf-dist/tex/latex/proposal/base/proposal.sty)
* look for linelive
> \RequirePackage[style=numeric,hyperref=auto,defernumbers=true,giveninits=true,maxbibnames=9,maxcitenames=3]{biblatex}[2010/11-19]  
> \RequirePackage[style=alphabetic,hyperref=auto,defernumbers=true,giveninits=true,maxbibnames=9,maxcitenames=3]{biblatex}[2010/11-19]

* add option of "backend=bibtex", so the above two lines become the following:

> \RequirePackage[style=numeric,hyperref=auto,defernumbers=true,giveninits=true,maxbibnames=9,maxcitenames=3,backend=bibtex]{biblatex}[2010/11-19]  
> \RequirePackage[style=alphabetic,hyperref=auto,defernumbers=true,giveninits=true,maxbibnames=9,maxcitenames=3,backend=bibtex]{biblatex}[2010/11-19]

Afterwards, it should work!
Good luck!

