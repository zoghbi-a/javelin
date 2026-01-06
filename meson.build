project('javelin', 'c', 'fortran', version: '0.36')
version = meson.project_version()

py_mod = import('python')
py = py_mod.find_installation(pure: false)
py_dep = py.dependency()

foreach subdir : ['', 'gp', 'gp/cov_funs', 'emcee_internal']
  py_sources = run_command(['sh', '-c', 'ls javelin/' + subdir + '/*.py'], check: true).stdout().strip().split()
  py.install_sources(
      py_sources,
      subdir: 'javelin/' + subdir
  )
endforeach

f_sources = run_command(['sh', '-c', 'ls javelin/blas_wrap.f blas/BLAS/*.f'], check: true).stdout().strip().split()
foreach x : ['dpotrs','dpotrf','dpotf2','ilaenv','dlamch','ilaver','ieeeck','iparmq']
  f_sources += ['lapack/double/' + x + '.f']
endforeach

incdir_numpy = run_command(py,
  ['-c', 'import numpy; print(numpy.get_include())'],
  check : true
).stdout().strip()

incdir_f2py = run_command(py,
    ['-c', 'import os; os.chdir(".."); import numpy.f2py; print(numpy.f2py.get_include())'],
    check : true
).stdout().strip()
inc_np = include_directories(incdir_numpy, incdir_f2py)

compile_flags = [
    '-Ofast',
    '-Wall',
    '--pedantic',
    '-fno-second-underscore',
    '-fno-automatic',
    '-fPIC'
]

linalg_utils_source = custom_target('linalg_utilsmodule.c',
  input : ['javelin/gp/linalg_utils.f'] + f_sources,
  output : ['linalg_utilsmodule.c', 'linalg_utils-f2pywrappers.f'],
  command : [py, '-m', 'numpy.f2py', '@INPUT@', '-m', 'linalg_utils', '--lower']
)

py.extension_module('linalg_utils',
  ['javelin/gp/linalg_utils.f', f_sources, linalg_utils_source],
  incdir_f2py / 'fortranobject.c',
  include_directories: inc_np,
  fortran_args: compile_flags,
  dependencies : [py_dep],
  install : true,
  subdir: 'javelin/gp'
)

incomplete_chol_source = custom_target('incomplete_cholmodule.c',
  input : ['javelin/gp/incomplete_chol.f'] + f_sources,
  output : ['incomplete_cholmodule.c', 'incomplete_chol-f2pywrappers.f'],
  command : [py, '-m', 'numpy.f2py', '@INPUT@', '-m', 'incomplete_chol', '--lower']
)

py.extension_module('incomplete_chol',
  ['javelin/gp/incomplete_chol.f', f_sources, incomplete_chol_source],
  incdir_f2py / 'fortranobject.c',
  include_directories: inc_np,
  fortran_args: compile_flags,
  dependencies : [py_dep],
  install : true,
  subdir: 'javelin/gp'
)

isotropic_cov_funs_source = custom_target('isotropic_cov_funsmodule.c',
  input : ['javelin/gp/cov_funs/isotropic_cov_funs.f'],
  output : ['isotropic_cov_funsmodule.c', 'isotropic_cov_funs-f2pywrappers.f'],
  command : [py, '-m', 'numpy.f2py', '@INPUT@', '-m', 'isotropic_cov_funs', '--lower']
)

py.extension_module('isotropic_cov_funs',
  ['javelin/gp/cov_funs/isotropic_cov_funs.f', 'blas/BLAS/dscal.f', isotropic_cov_funs_source],
  incdir_f2py / 'fortranobject.c',
  include_directories: inc_np,
  fortran_args: compile_flags,
  dependencies : [py_dep],
  install : true,
  subdir: 'javelin/gp/cov_funs'
)

distances_source = custom_target('distancesmodule.c',
  input : ['javelin/gp/cov_funs/distances.f'],
  output : ['distancesmodule.c', 'distances-f2pywrappers.f'],
  command : [py, '-m', 'numpy.f2py', '@INPUT@', '-m', 'distances', '--lower']
)

py.extension_module('distances',
  ['javelin/gp/cov_funs/distances.f', distances_source],
  incdir_f2py / 'fortranobject.c',
  include_directories: inc_np,
  fortran_args: compile_flags,
  dependencies : [py_dep],
  install : true,
  subdir: 'javelin/gp/cov_funs'
)

spear_covfunc_source = custom_target('spear_covfuncmodule.c',
  input : ['javelin/spear_covfunc.f90'],
  output : ['spear_covfuncmodule.c', 'spear_covfunc-f2pywrappers2.f90'],
  command : [py, '-m', 'numpy.f2py', '@INPUT@', '-m', 'spear_covfunc', '--lower']
)

py.extension_module('spear_covfunc',
  ['javelin/spear_covfunc.f90', spear_covfunc_source],
  incdir_f2py / 'fortranobject.c',
  include_directories: inc_np,
  fortran_args: compile_flags,
  dependencies : [py_dep],
  install : true,
  subdir: 'javelin/'
)

# py.extension_module('spear_covfunc',
#   ['javelin/spear_covfunc.f90'],
#   include_directories: inc_np,
#   fortran_args: compile_flags,
#   dependencies : [py_dep],
#   install : true,
#   #subdir: 'javelin/'
# )

# compile_flags_j = ' '.join(compile_flags)

# fcompiler = meson.get_compiler('fortran')
# xstarlib = fcompiler.find_library('xstar_' + hea_version, dirs: [headas / 'lib'])
# hea_dep = [xstarlib]


# pyx_source = custom_target('pyxmodule.c',
#   input : ['pyxstar/pyx.f90'],
#   output : ['pyxmodule.c', 'pyx-f2pywrappers2.f90'],
#   command : [py, '-m', 'numpy.f2py', '@INPUT@', '-m', 'pyx', '--lower']
# )

# inc_np = include_directories(incdir_numpy, incdir_f2py)
# inc_headas = ['@headas@/include']

# py.extension_module('pyx',
#   ['pyxstar/pyx.f90', pyx_source],
#   incdir_f2py / 'fortranobject.c',
#   include_directories: inc_np,
#   fortran_args: compile_flags,
#   dependencies : [py_dep] + hea_dep,
#   install : true,
#   subdir: 'pyxstar'
# )

# python_sources = [
#     'pyxstar/__init__.py',
#     'pyxstar/core.py'
# ]
# py.install_sources(
#     python_sources,
#     subdir: 'pyxstar'
# )