include $(TOPDIR)/rules.mk

PKG_NAME:=sqm-autorate-nss
PKG_VERSION:=20261127
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/nihilt/sqm-autorate-nss.git
PKG_SOURCE_VERSION:=da7c89412c231b914648bdfa79942ea9b7ed8db6
PKG_MIRROR_HASH:=skip

PKG_MAINTAINER:=nihilt <56614537+nihilt@users.noreply.github.com>
PKG_LICENSE:=GPL-3.0-only
PKG_LICENSE_FILES:=LICENSE

include $(INCLUDE_DIR)/package.mk

SRC_ROOT:=$(PKG_BUILD_DIR)/files

define Package/sqm-autorate-nss
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Quality of Service
  TITLE:=Latency-aware rate control for the NSS SQM shaper
  URL:=https://github.com/nihilt/sqm-autorate-nss
  PKGARCH:=all
  DEPENDS:=+sqm-scripts +tc +uci +procd +logrotate +fping +iputils-ping \
	+perl +perlbase-essential +perlbase-fcntl +perlbase-io +perlbase-ipc +perlbase-posix \
	+perlbase-selectsaver +perlbase-symbol +perlbase-tie +perlbase-time
endef

define Package/sqm-autorate-nss/description
  A daemon that measures latency with fping and moves the rate of the NSS shaper (nsstbl)
  that nss-rk.qos builds, up when the line is quiet and down when queues build.
  Ships profiles, the helpers sqm-status and switch-profile, and a procd init script.
  Settings live in memory unless you ask for them to be kept across a reboot.
endef

define Package/sqm-autorate-nss/conffiles
/etc/sqm-default
/etc/sqm-profiles/sqm-autorate-custom.conf
/etc/sqm-profiles/sqm-autorate-debug.conf
/etc/sqm-profiles/sqm-autorate-gaming.conf
/etc/sqm-profiles/sqm-autorate-performance.conf
/etc/sqm-profiles/sqm-autorate-streaming.conf
/etc/logrotate.d/sqm-autorate
endef

define Build/Configure
endef

define Build/Compile
endef

define Build/Prepare
	$(call Build/Prepare/Default)
endef

define Package/sqm-autorate-nss/install
	$(INSTALL_DIR) $(1)
	$(CP) $(SRC_ROOT)/* $(1)/
	find $(1) -type f -exec chmod 644 {} +
	chmod 755 $(1)/etc/init.d/sqm-autorate \
		$(1)/usr/bin/sqm-autorate.pl \
		$(1)/usr/bin/sqm-status \
		$(1)/usr/bin/switch-profile
endef

$(eval $(call BuildPackage,sqm-autorate-nss))
