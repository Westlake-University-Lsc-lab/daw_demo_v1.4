SUBDIRS=src

dist_noinst_HEADERS = inc/conio.h inc/DAWDemoConst.h inc/DAWDemoFunc.h inc/keyb.h

dawconfdir = /etc/DAW_Demo

dist_dawconf_DATA = \
	DAW_Config.txt

install-data-hook:
	chmod a+rw $(DESTDIR)$(dawconfdir)/DAW_Config.txt
