# Process this file with autoconf to produce a configure script.
AC_PREREQ([2.69])
AC_INIT([scim-pinyin], [0.5.92], [https://github.com/scim-im/scim-pinyin/issues])
AC_CONFIG_SRCDIR([src/scim_pinyin_imengine.h])
AC_CONFIG_HEADERS([config.h])
AC_CONFIG_AUX_DIR([build-aux])
AC_CONFIG_MACRO_DIR([m4])

SCIM_VERSION=1.5.0
AC_SUBST(SCIM_VERSION)

GETTEXT_PACKAGE=scim-pinyin
AC_SUBST(GETTEXT_PACKAGE)
AC_DEFINE_UNQUOTED(GETTEXT_PACKAGE,"$GETTEXT_PACKAGE", [The gettext domain])

AM_INIT_AUTOMAKE([foreign])

AM_GNU_GETTEXT_VERSION([0.21])
AM_GNU_GETTEXT([external])

LT_INIT([dlopen disable-static])

# Checks for programs.
AC_PROG_CXX
AC_PROG_CC
AC_LANG([C++])

AC_C_INLINE
AC_TYPE_SIZE_T

# Check SCIM
PKG_CHECK_MODULES(SCIM, [scim >= $SCIM_VERSION])

# The setup module is a GTK4 plugin for the SCIM setup tool.
PKG_CHECK_MODULES(SCIM_GTKUTILS, [scim-gtkutils >= $SCIM_VERSION],
                  [SCIM_HAS_GTKUTILS=yes], [SCIM_HAS_GTKUTILS=no])
AM_CONDITIONAL(SCIM_BUILD_SETUP, [test "$SCIM_HAS_GTKUTILS" = "yes"])

# Checks for header files.
AC_CHECK_HEADERS([langinfo.h libintl.h])

# Checks for library functions.
AC_CHECK_FUNCS([gettimeofday nl_langinfo setlocale localtime_r])

# libtool option to control which symbols are exported
# right now, symbols starting with _ are not exported
LIBTOOL_EXPORT_OPTIONS='-export-symbols-regex "^[[^_]].*"'
AC_SUBST(LIBTOOL_EXPORT_OPTIONS)

# Extra args.
AC_ARG_ENABLE(debug,
    AS_HELP_STRING([--enable-debug], [turn on debugging]),
    [], [enable_debug=no])
if test "$enable_debug" = "yes"; then
  AC_DEFINE(ENABLE_DEBUG,1,[Define this to enable the debug facility in libscim])
  CFLAGS="$CFLAGS -g"
  CXXFLAGS="$CXXFLAGS -g"
fi

AC_ARG_ENABLE(tools,
    AS_HELP_STRING([--enable-tools], [build the data generation tools]),
    [], [enable_tools=no])
AM_CONDITIONAL(ENABLE_TOOLS, [test "x$enable_tools" = "xyes"])

SCIM_ICONDIR=`$PKG_CONFIG --variable=icondir scim`
SCIM_MODULEDIR=`$PKG_CONFIG --variable=moduledir scim`
SCIM_DATADIR=`$PKG_CONFIG --variable=scimdatadir scim`

if test "x$SCIM_ICONDIR" = "x"; then
  SCIM_ICONDIR=${datadir}/scim/icons
fi

if test "x$SCIM_MODULEDIR" = "x"; then
  SCIM_MODULEDIR=${libdir}/scim-1.0
fi

if test "x$SCIM_DATADIR" = "x"; then
  SCIM_DATADIR=${datadir}/scim
fi

AC_SUBST(SCIM_ICONDIR)
AC_SUBST(SCIM_MODULEDIR)
AC_SUBST(SCIM_DATADIR)

SCIM_PINYIN_DATADIR=$SCIM_DATADIR/pinyin
AC_SUBST(SCIM_PINYIN_DATADIR)

AC_CONFIG_FILES([Makefile
                 src/Makefile
                 data/Makefile
                 po/Makefile.in
                 scim-pinyin.spec])
AC_OUTPUT
