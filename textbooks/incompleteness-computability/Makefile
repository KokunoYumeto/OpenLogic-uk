# Неповнота й обчислюваність
# Makefile

# YOU DO NOT HAVE TO USE THIS MAKEFILE
# Just run latexmk -r ../../latexmkrc on whichever tex file you want to compile

.PHONY: FORCE_MAKE all print clean

all: ic-screen-uk.pdf ic-print-uk.pdf ic-print-cover-uk.pdf index.html

print: ic-print-uk.pdf ic-print-cover-uk.pdf

# the cover reads the number of pages of the print version
ic-print-cover-uk.pdf: ic-print-uk.pdf

%-uk.pdf: %.tex FORCE_MAKE
	latexmk -r ../../latexmkrc $<

# the page of the book on builds.openlogicproject.org, made from README.md
index.html: README.md ../../../../misc/index-template.html ic-screen-uk.pdf
	convert ic-screen-uk.pdf[0] ic.png
	pandoc --template ../../../../misc/index-template.html -f markdown -t html -o index.html README.md

clean:
	latexmk -r ../../latexmkrc -c ic-screen.tex ic-print.tex ic-print-cover.tex
