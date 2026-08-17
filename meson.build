# SPDX-License-Identifier:  Apache-2.0
project('hwmon-dbus', [ 'c' ],
   version : '1.0',
   license : 'Apache-2.0',
   license_files : 'LICENSE',
   default_options : [
      'warning_level=3',
   ],
   meson_version : '>=1.1',
)

_cc = meson.get_compiler('c')
_extra_c_args = _cc.get_supported_arguments([
   '-Wconversion', '-Wshadow',
])

install_headers(['hwmon_core.h'])

deps = [
  dependency('dbus-1')
]

lib = library('hwmoncore', 'hwmon_core.c',
  c_args : _extra_c_args,
  dependencies : deps,
  install : true)

executable('hwmon_dbus', 'hwmon_dbus.c',
  c_args : _extra_c_args,
  link_with : lib,
  install : true)

executable('hwmon_monitor', 'hwmon_monitor.c',
  c_args : _extra_c_args,
  link_with : lib,
  install : true)

# optional to install systemd service
systemd_systemdsystemunitdir = get_option('systemdsystemunitdir')
install_systemdunitdir = (systemd_systemdsystemunitdir != '')

if install_systemdunitdir

  data_conf = configuration_data()
  data_conf.set('bindir', join_paths(get_option('prefix'), get_option('bindir')))

  services = ['hwmon.service.in']

  foreach service: services
    configure_file(
      input: service,
      output: '@BASENAME@',
      install_dir: systemd_systemdsystemunitdir,
      configuration: data_conf,
    )
 endforeach

endif
