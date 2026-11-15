vkd3d_proton_needs_defs = not vkd3d_is_msvc

vkd3d_proton_lib = shared_library('vkd3d-proton', 'main.c',
  name_prefix         : '',
  dependencies        : [ vkd3d_dep, lib_gdi32 ],
  include_directories : vkd3d_private_includes,
  install             : true,
  objects             : vkd3d_proton_needs_defs ? 'vkd3d-proton.def' : [],
  vs_module_defs      : 'vkd3d-proton.def')
