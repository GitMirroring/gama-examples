GAMA=../../../gama
XML2SQL=$(GAMA)/bin/gama-local-xml2sql
SQLFILES=$(shell find ../input/ -type f -name *.gkf | sed s/gkf/sql/)
SQLITEDB=examples.db
all:
	@echo
	@echo make build-sqlite3-examples.db
	@echo

build-sqlite3-examples.db:
	make    $(XML2SQL)
	rm -f   $(SQLITEDB)
	make    clean-sql
	sqlite3 $(SQLITEDB) < $(GAMA)/xml/gama-local-schema.sql
	make    sql
	make    clean-sql

sql: $(SQLFILES)

%.sql : %.gkf
	$(XML2SQL) $(shell basename $< .gkf) $< $@
	sqlite3 $(SQLITEDB) < $@

clean-sql:
	rm -rfv $(SQLFILES)

$(XML2SQL):
	make -C $(GAMA)
