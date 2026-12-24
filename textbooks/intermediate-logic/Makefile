# Логіка: середній рівень
# Makefile

# YOU DO NOT HAVE TO USE THIS MAKEFILE
# Just run latexmk -r ../../latexmkrc on whichever tex file you want to compile

.PHONY: FORCE_MAKE all print clean

all: il-screen-uk.pdf il-print-uk.pdf il-print-cover-uk.pdf index.html

print: il-print-uk.pdf il-print-cover-uk.pdf

# the cover reads the number of pages of the print version
il-print-cover-uk.pdf: il-print-uk.pdf

%-uk.pdf: %.tex FORCE_MAKE
	latexmk -r ../../latexmkrc $<

# the page of the book on builds.openlogicproject.org, made from README.md
index.html: README.md ../../../../misc/index-template.html il-screen-uk.pdf
	convert il-screen-uk.pdf[0] il.png
	pandoc --template ../../../../misc/index-template.html -f markdown -t html -o index.html README.md

clean:
	latexmk -r ../../latexmkrc -c il-screen.tex il-print.tex il-print-cover.tex
