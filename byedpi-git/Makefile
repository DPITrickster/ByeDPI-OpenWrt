include $(TOPDIR)/rules.mk

PKG_NAME:=byedpi-git

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/hufrea/byedpi.git
PKG_BRANCH:=main
PKG_REV:=$(shell git ls-remote $(PKG_SOURCE_URL) $(PKG_BRANCH) | cut -b -7)

ifeq ($(strip $(PKG_REV)),)
  $(error Unable to resolve the latest commit of $(PKG_BRANCH) from $(PKG_SOURCE_URL); check Git and network access)
endif

PKG_VERSION:=0.17.3~$(PKG_REV)
PKG_RELEASE:=1
PKG_SOURCE_VERSION:=$(PKG_REV)
PKG_MAINTAINER:=DPITrickster <DPITrickster@tutamail.com>

PKG_SOURCE_SUBDIR:=$(PKG_NAME)-$(PKG_VERSION)
PKG_SOURCE:=$(PKG_SOURCE_SUBDIR).tar.zst
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_SOURCE_SUBDIR)

PKG_MIRROR_HASH:=skip

PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/byedpi-git
  SECTION:=net
  CATEGORY:=Network
  TITLE:=ByeDPI - DPI bypass SOCKS proxy (latest git commit)
  URL:=https://github.com/hufrea/byedpi
endef

define Package/byedpi-git/description
  Local SOCKS proxy server implementing methods to bypass Deep Packet Inspection (latest git commit).
endef

define Package/byedpi-git/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/ciadpi $(1)/usr/bin/ciadpi

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/byedpi.init $(1)/etc/init.d/byedpi

	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/byedpi.config $(1)/etc/config/byedpi
endef

$(eval $(call BuildPackage,byedpi-git))
