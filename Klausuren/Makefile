# Beispielklausuren GET 1 + 2 -- Build
#   make        -> klausurA/B (Klausur + Musterloesung) nach build/
TEXINPUTS := $(CURDIR):$(CURDIR)/../Tutorium2/vorlage//:
LATEX := TEXINPUTS=$(TEXINPUTS) pdflatex -interaction=nonstopmode -halt-on-error -output-directory=build

all: build/klausurA.pdf build/klausurA_loesung.pdf build/klausurB.pdf build/klausurB_loesung.pdf

build/klausur%_loesung.pdf: klausur%.tex get-klausur.sty
	@mkdir -p build
	$(LATEX) -jobname=klausur$*_loesung "\def\mitloesung{1}\input{klausur$*.tex}" >/dev/null
	$(LATEX) -jobname=klausur$*_loesung "\def\mitloesung{1}\input{klausur$*.tex}" >/dev/null

build/klausur%.pdf: klausur%.tex get-klausur.sty
	@mkdir -p build
	$(LATEX) -jobname=klausur$* "\def\mitloesung{0}\input{klausur$*.tex}" >/dev/null
	$(LATEX) -jobname=klausur$* "\def\mitloesung{0}\input{klausur$*.tex}" >/dev/null

clean:
	rm -f build/*.aux build/*.log build/*.out
