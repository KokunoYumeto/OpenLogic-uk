# Множини, логіка, обчислення
# Makefile

# YOU DO NOT HAVE TO USE THIS MAKEFILE
# Just run latexmk -r ../../latexmkrc on whichever tex file you want to compile

.PHONY: FORCE_MAKE all print clean

all: slc-screen-uk.pdf slc-print-uk.pdf slc-print-cover-uk.pdf index.html

print: slc-print-uk.pdf slc-print-cover-uk.pdf

# the cover reads the number of pages of the print version
slc-print-cover-uk.pdf: slc-print-uk.pdf

%-uk.pdf: %.tex FORCE_MAKE
	latexmk -r ../../latexmkrc $<

# the page of the book on builds.openlogicproject.org, made from README.md
index.html: README.md ../../../../misc/index-template.html slc-screen-uk.pdf
	convert slc-screen-uk.pdf[0] slc.png
	pandoc --template ../../../../misc/index-template.html -f markdown -t html -o index.html README.md

clean:
	latexmk -r ../../latexmkrc -c slc-screen.tex slc-print.tex slc-print-cover.tex
