SUBDIRS = \
	images \
	policy \
	sessions \
	xsessions \
	applications

libexec_SCRIPTS = \
	gooroom-initial-setup-proxy

lightdm_confdir = $(sysconfdir)/lightdm/lightdm.conf.d
lightdm_conf_DATA = \
	95_gooroom-initial-setup.conf

systemd_unitdir = /lib/systemd/system
systemd_unit_DATA = \
	gooroom-initial-setup-cleanup.service
