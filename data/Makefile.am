SUBDIRS = \
	images \
	policy \
	sessions \
	xsessions \
	applications

libexec_SCRIPTS = \
	gooroom-initial-setup-proxy \
	gooroom-initial-setup-cleanup

lightdm_confdir = $(sysconfdir)/lightdm/lightdm.conf.d
lightdm_conf_DATA = \
	95_gooroom-initial-setup.conf

systemd_unitdir = /usr/lib/systemd/system
systemd_unit_DATA = \
	gooroom-initial-setup-cleanup.service

gsettings_overridedir = $(datadir)/glib-2.0/schemas
gsettings_override_DATA = \
	99_gooroom-initial-setup.gschema.override
