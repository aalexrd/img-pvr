if with_platform_wayland
  wp_dir = dep_wl_protocols.get_variable('pkgdatadir')
  wp_protos = {
    'fifo-v1' : 'staging/fifo/fifo-v1.xml',
    'commit-timing-v1' : 'staging/commit-timing/commit-timing-v1.xml',
    'linux-dmabuf-unstable-v1' : 'unstable/linux-dmabuf/linux-dmabuf-unstable-v1.xml',
    'presentation-time' : 'stable/presentation-time/presentation-time.xml',
    'tearing-control-v1' : 'staging/tearing-control/tearing-control-v1.xml',
    'linux-drm-syncobj-v1' : 'staging/linux-drm-syncobj/linux-drm-syncobj-v1.xml',
    'color-management-v1' : 'staging/color-management/color-management-v1.xml',
  }
  wp_files = {}
  foreach name, xml : wp_protos
    wp_files += {name : mod_wl.scan_xml(join_paths(wp_dir, xml), client : true, server : false, public : false)}
  endforeach
endif

if with_platform_wayland
  libloader_wayland_helper = static_library(
    'loader_wayland_helper',
    'loader_wayland_helper.c',
    wp_files['presentation-time'],
    gnu_symbol_visibility : 'hidden',
    include_directories : [inc_include, inc_src, inc_gallium],
    dependencies : [
      idep_mesautil,
      dep_wayland_client,
    ],
    build_by_default : false,
  )
else
  libloader_wayland_helper = []
endif
