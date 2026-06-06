# xemacs-base - Fundamental XEmacs support, you almost certainly need this.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-xemacs-base VERSION 2.47 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_xemacs-base "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME xemacs-base
  VERSION 2.47
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES ""
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"

  ELCS
    add-log.elc advice.elc annotations.elc assoc.elc autoload-operators.elc
    bytedecl.elc case-table.elc
    chistory.elc comint.elc comint-xemacs.elc compile.elc debug.elc
    ebuff-menu.elc echistory.elc ehelp.elc edmacro.elc
    electric.elc enriched.elc env.elc facemenu.elc ffap.elc field.elc
    file-util.elc subr-more.elc simple-more.elc rcfiles.elc
    helper.elc imenu.elc iso-syntax.elc macros.elc novice.elc outline.elc
    passwd.elc pp.elc regi.elc ring.elc shell.elc
    skeleton.elc sort.elc thing.elc time-stamp.elc timer-funcs.elc
    timezone.elc tq.elc xbm-button.elc xpm-button.elc rx.elc

  DATA_FILES etc/enriched.doc
  DATA_DEST "."
)
