# This Makefile will work only with GNU make.

ifeq ($(TOPDIR),)
	TOPDIR = ..
endif

OSNAME=$(shell uname -s)
# OPTFLAGS ?= -O2 -g
# WARNFLAGS ?= -Wall -Wstrict-prototypes
CFLAGS ?= -O2 -g -Wall
CFLAGS += $(OPTFLAGS) $(WARNFLAGS) -I../include -I../usr \
		-D$(OSNAME) -D_GNU_SOURCE -fvisibility=hidden \
		-I../libopeniscsiusr

#CFLAGS += -Wall -Werror -Wextra -fvisibility=hidden -fPIC
#CFLAGS += -I../libopeniscsiusr -I../include -I../usr
#CFLAGS += $(shell $(PKG_CONFIG) --cflags libkmod)
CFLAGS += -DSBINDIR=\"$(SBINDIR)\"
CFLAGS += -DISCSI_DB_ROOT=\"$(DBROOT)\"
CFLAGS += -DISCSI_VERSION_STR=\"$(ISCSI_VERSION_STR)\"

CFLAGS += -L../redhat-linux-build
LDLIBS += -lopeniscsiusr -lkmod -lcrypto

LIB = libiscsi.so.0
TESTS = tests/test_discovery_sendtargets tests/test_discovery_firmware
TESTS += tests/test_login tests/test_logout tests/test_params
TESTS += tests/test_get_network_config tests/test_get_initiator_name
TESTS += tests/test_set_auth tests/test_get_auth

COMMON_SRCS = sysdeps.o
# sources shared between iscsid, iscsiadm and iscsistart
ISCSI_LIB_SRCS = netlink.o transport.o cxgbi.o be2iscsi.o iscsi_timer.o initiator_common.o iscsi_err.o session_info.o iscsi_util.o io.o auth.o discovery.o login.o log.o iface.o idbm.o sysfs.o iscsi_sysfs.o iscsi_net_util.o iscsid_req.o iser.o uip_mgmt_ipc.o
FW_PARAM_SRCS = fw_entry.o prom_lex.o prom_parse.tab.o fwparam_ppc.o fwparam_sysfs.o

# sources shared with the userspace utils, note we build these separately
# to get PIC versions.
COMMON_OBJS = $(patsubst %.o, common-objs/%.o, $(COMMON_SRCS))
USR_OBJS = $(patsubst %.o, usr-objs/%.o, $(ISCSI_LIB_SRCS) local_strings.o)
FW_OBJS = $(patsubst %.o, fw-objs/%.o, $(FW_PARAM_SRCS))

# Flags for the tests
tests/% : CFLAGS += -I.

all: lib tests html

lib: $(LIB)
tests: $(TESTS)

common-objs/%.o: ../sysdeps/%.c
	mkdir -p common-objs
	$(CC) $(CFLAGS) -c $< -o $@ $(LDFLAGS) $(LDLIBS)

usr-objs/%.o: ../usr/%.c
	mkdir -p usr-objs
	$(CC) $(CFLAGS) -c $< -o $@ $(LDFLAGS) $(LDLIBS)

fw-objs/%.o: ../usr/fwparam_ibft/%.c
	mkdir -p fw-objs
	$(CC) $(CFLAGS) -c $< -o $@ $(LDFLAGS) $(LDLIBS)

$(LIB): CFLAGS += -fPIC

$(LIB): $(COMMON_OBJS) $(FW_OBJS) $(USR_OBJS) libiscsi.o
	$(CC) $(CFLAGS) -shared -Wl,-soname,$(LIB) $^ -o $@ $(LDFLAGS) $(LDLIBS)
	ln -s -f $(LIB) libiscsi.so

$(TESTS): $(FW_OBJS) $(COMMON_OBJS) $(USR_OBJS) $(LIB)

html: libiscsi.h libiscsi.doxy
	doxygen libiscsi.doxy

clean:
	rm -rf *.o common-objs usr-objs fw-objs libuip-objs libiscsi.so* \
			.depend *~ html $(TESTS) tests/*~

depend:
	gcc $(CFLAGS) -M `ls *.c` > .depend

-include .depend ../usr/.depend
