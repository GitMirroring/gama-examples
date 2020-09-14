GAMA=../../../gama/bin/gama-local
VERSION=`$(GAMA) --version | awk '/gama-local/{print $$4}'`

.PHONY: results archive

all:
	@if [ ! -d results ]; then                                 \
		echo -en "\n\ndirectory 'results' does not exist"  \
		          " -- run 'make update' first\n\n\n";     \
		exit 1;                                            \
	fi
	make svd gso cholesky envelope

update:
	@if [ ! -d results ]; then mkdir results; fi
	@for g in `find input -name *.gkf | grep .gkf$$` compare;   \
	    do                                                      \
	      if [ ! -h results/`echo $$g | sed "s/.*\///"` ]; then \
	         ln -s ../$$g results;                              \
              fi;                                                   \
	    done

svd:
	$(eval export ALGORITHM := $@)
	make run

gso:
	$(eval export ALGORITHM := $@)
	make run

cholesky:
	$(eval export ALGORITHM := $@)
	make run

envelope:
	$(eval export ALGORITHM := $@)
	make run

run:
	@(cd results;                                         \
	for i in *.gkf;                                       \
	   do                                                 \
	      echo `date +%T`  $(VERSION)-$(ALGORITHM) $$i;   \
	      $(GAMA) --algorithm $(ALGORITHM)  $$i           \
                      --text $$i-$(VERSION)-$(ALGORITHM)      \
                      --xml  $$i-$(VERSION)-$(ALGORITHM).xml; \
           done;                                              \
	echo --------;                                        \
	date +%T; )

clean:
	rm -f `find . -name "*[\~\#]*"`
	rm -f results/*.gkf
	make update

archive:
	tar czvf gama-local-examples-`date -I`.tar.gz --exclude=results *

# ----------------------------------------------------------------------------

