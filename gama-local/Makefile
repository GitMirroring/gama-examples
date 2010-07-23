#
#  $Id: Makefile,v 1.12 2008/03/30 16:07:55 cepek Exp $ 
#

GAMA=$(shell pwd)/../../gama/gama-local/gama-local
VERSION=`$(GAMA) 2>&1 | awk '/version/{print $$7}'`

.PHONY: results archive

all:
	@if [ ! -d results ]; then                                 \
		echo -en "\n\ndirectory 'results' does not exist"  \
		          " -- run 'make update' first\n\n\n";     \
		exit 1;                                            \
	fi
	make svd gso cholesky

update:
	@if [ ! -d results ]; then mkdir results; fi
	@for g in `find input -name *.gkf | grep .gkf$$` compare;   \
	    do                                                      \
	      if [ ! -h results/`echo $$g | sed "s/.*\///"` ]; then \
	         ln -s ../$$g results;                              \
              fi;                                                   \
	    done

# results:
# 	@make .test-gama
# 	make svd


svd:
	@make .test-gama
	@(cd results;                                 \
	for i in *.gkf;                               \
	   do                                         \
	      echo `date +%T` $(VERSION)-svd $$i;     \
	      $(GAMA)  --algorithm svd  $$i           \
                       --text $$i-$(VERSION)-svd      \
	               --xml  $$i-$(VERSION)-svd.xml; \
	   done;                                      \
	echo --------;                                \
	date +%T; )

gso:
	@make .test-gama
	@(cd results;                                \
	for i in *.gkf;                              \
	   do                                        \
	      echo `date +%T`  $(VERSION)-gso $$i;   \
	      $(GAMA) --algorithm gso  $$i           \
                      --text $$i-$(VERSION)-gso      \
                      --xml  $$i-$(VERSION)-gso.xml; \
	   done;                                     \
	echo --------;                               \
	date +%T; )

cholesky:
	@make .test-gama
	@(cd results;                                     \
	for i in *.gkf;                                   \
	   do                                             \
	      echo `date +%T`  $(VERSION)-cholesky $$i;   \
	      $(GAMA) --algorithm cholesky  $$i           \
                      --text $$i-$(VERSION)-cholesky      \
                      --xml  $$i-$(VERSION)-cholesky.xml; \
           done;                                          \
	echo --------;                                    \
	date +%T; )

envelope:
	@make .test-gama
	@(cd results;                                     \
	for i in *.gkf;                                   \
	   do                                             \
	      echo `date +%T`  $(VERSION)-envelope $$i;   \
	      $(GAMA) --algorithm envelope  $$i           \
                      --text $$i-$(VERSION)-envelope      \
                      --xml  $$i-$(VERSION)-envelope.xml; \
           done;                                          \
	echo --------;                                    \
	date +%T; )

.test-gama:
	@if [ ! -f $(GAMA) ]; then  \
	   echo; \
	   echo "******  File not found: $(GAMA)"; \
	   echo "******  Edit Makefile !"; \
	   echo; exit 1; \
	fi
clean:
	rm -f `find . -name "*[\~\#]*"`
	rm -f results/*.gkf
	make update

archive:
	tar czvf gama-local-examples-`date -I`.tar.gz --exclude=results *

# ----------------------------------------------------------------------------

