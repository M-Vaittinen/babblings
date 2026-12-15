COMPONENT=iio
all: $(COMPONENT).pdf

 $(COMPONENT).pdf: $(COMPONENT).tex chapters/*
	pdflatex $(COMPONENT).tex

clean:
	rm -rf $(COMPONENT).pdf

clean_intermediate:
	rm -rf $(COMPONENT).log
	rm -rf $(COMPONENT).nav
	rm -rf $(COMPONENT).out
	rm -rf $(COMPONENT).snm
	rm -rf $(COMPONENT).vrb
	rm -rf $(COMPONENT).toc
	rm -rf $(COMPONENT).aux
