#
# Copyright © 1988-2024 Keith Packard and Bart Massey.
# All Rights Reserved.  See the file COPYING in this directory
# for licensing information.
#

tests = [
  'scanf.5c',
  'scanftest.5c',
  'parseargstest.5c',
  'stdinscripttest.5c',
  'historytest.5c',
  'globtest.5c',
  'stdnulltest.5c',
  'gammaprectest.5c',
  'rootexponenttest.5c',
  'complexlogpowtest.5c',
  'hyperbolicroundtest.5c',
  'archyperbolicroundtest.5c',
  'complextantest.5c',
  'complexroundtest.5c',
  'complexprecisiontest.5c',
  'complexinverseroundtest.5c',
  'ctypetest.5c',
  'printftest.5c',
  'autoimporttest.5c',
  'primesievetest.5c',
  'prngseedtest.5c',
  'addrstringtest.5c',
  'shiftntest.5c',
  'dirnametest.5c',
  'csvtest.5c',
  'svgtest.5c',
  'gcdtest.5c',
  'bitwisetest.5c',
  'remaindertest.5c',
  'imprecisetest.5c',
  'realstringtest.5c',
  'floatprinttest.5c',
  'hyperbolictest.5c',
  'erftest.5c',
  'intmathtest.5c',
  'powtest.5c',
  'complexfunctest.5c',
  'exceptionargstest.5c',
  'constfoldtest.5c',
  'noncalltest.5c',
  'hugeinttest.5c',
  'implicitdimtest.5c',
  'lvaluetest.5c',
  'catcherrortest.5c',
  'emptycomptest.5c',
  'bigarraytest.5c',
  'unionmembertest.5c',
  'recursivetypetest.5c',
  'hashuninittest.5c',
  'hashresizetest.5c',
  'hashcopytest.5c',
  'hashreftest.5c',
  'structequaltest.5c',
  'sleepzerotest.5c',
  'sleepsignaltest.5c',
  'killtest.5c',
  'stringindextest.5c',
  'hashdefaulttest.5c',
  'karatsubatest.5c',
  'inttest.5c',
  'optest.5c',
  'orderofoptest.5c',
  'rattest.5c',
  'reftest.5c',
  'arraytest.5c',
  'modtest.5c',
  'hashtest.5c',
  'signal.5c',
  'round.5c',
  'fround.5c',
  'sqrttest.5c',
  'cbrttest.5c',
  'sincostest.5c',
  'tantest.5c',
  'exptest.5c',
  'logtest.5c',
  'etest.5c',
  'gammatest.5c',
  'ldexptest.5c',
  'complextest.5c',
  'jntest.5c',
  'yntest.5c',
  'factorial.5c',
  'is_type.5c',
  'jsontest.5c',
  'datetest.5c',
  'string-file.5c',
  'filtertest.5c',
  'byteargtest.5c',
  'fputstest.5c',
  'sorttest.5c',
  'chacha_test.5c',
  'aestest.5c',
  'manylocalstest.5c',
  'floatprectest.5c',
  'semcounttest.5c',
  'reopentest.5c',
  'openmodetest.5c',
  'millistest.5c',
  'charrangetest.5c',
  'utf8leadtest.5c',
  'highfdtest.5c',
  'fdlimittest.5c',
  'stacklimittest.5c',
  'fgetstest.5c',
  'longstringtest.5c',
  'docstringtest.5c',
  'dowhiletest.5c',
  'prettytest.5c',
  'commenttest.5c',
  'formattest.5c',
  'vwidthtest.5c',
  'socketaddrtest.5c',
  'socketconnecttest.5c',
  'socketerrortest.5c',
  'threadprioritytest.5c',
  'semaphoreabandontest.5c',
  'atoibasetest.5c',
  'errortypetest.5c',
  'errordetailtest.5c',
  'makeuninittest.5c',
  'arraywalktest.5c',
  'arrayshrinktest.5c',
  'builtinargtest.5c',
  'exceptiondecltest.5c',
  'prettyprectest.5c',
  'prettystmttest.5c',
  'escapetest.5c',
  'utf8nametest.5c',
  'rationalprinttest.5c',
  'bignamespacetest.5c',
  'longlisttest.5c',
  'commandreleasetest.5c',
  'pipeexittest.5c',
  'funcnewlinetest.5c',
  'librarymissingtest.5c',
  'commandnametest.5c',
  'tailreturntest.5c',
  'noreturntest.5c',
  'floatshortesttest.5c',
  'complexprinttest.5c',
  'hashtypetest.5c',
  'ptrdiffrangetest.5c',
  'lookaheadtest.5c'
]

# Targets with 2038 problems can't run datelimittest
if cc.sizeof('time_t', prefix: '#include <time.h>') >= 8
  tests += ['datelimittest.5c']
endif

tests += ['foreignloadtest.5c']

# library loads C extensions only where nickle can load shared
# libraries; extensiontest.5c loads one built here, and neither is
# installed
if have_extern_syms and have_dlfcn_h and have_dlopen and have_dlsym
  extension = shared_module('extension', 'extension.c',
			    name_prefix: '',
			    include_directories: include_directories('..'))
  test('extensiontest.5c', nickle,
       args: files('extensiontest.5c'),
       depends: extension,
       env: test_env,
       workdir: meson.current_build_dir())
endif

extra_files = [
  'math-bits.5c'
  ]

prog_math_tables = find_program('math-tables.sh', required: true)
prog_bc = find_program('bc', required: true)
prog_fmt = find_program('fmt', required: true)
prog_tr = find_program('tr', required: true)
prog_expr = find_program('expr', required: true)

math_tables_dep = custom_target('math-tables.5c',
				command: [prog_math_tables, '-o', '@OUTPUT@'],
				output: 'math-tables.5c',
				env: {
				       'BC': prog_bc.full_path(),
				       'EXPR': prog_expr.full_path(),
				       'FMT': prog_fmt.full_path(),
				       'TR': prog_tr.full_path()
				     },
				depend_files: 'math-funcs.bc',
				install: true,
				install_dir: nickle_testdir
			       )

foreach test : tests
  test(test, nickle,
       args: files(test),
       depends: math_tables_dep,
       env: test_env,
       workdir: meson.current_build_dir(),
       timeout: 1000
      )
endforeach

# Finding a fraction's period and writing its digits took minutes for
# some fractions, and exit waited forever on a pipe nobody could read;
# fail quickly if they do again
quick_tests = ['repeatlengthtest.5c', 'repeatdigitstest.5c', 'unreadpipetest.5c']
foreach test : quick_tests
  test(test, nickle,
       args: files(test),
       env: test_env,
       workdir: meson.current_build_dir(),
       timeout: 60
      )
endforeach

# Errors in input named on the command line, and unhandled exceptions,
# must exit with an error status. Name these tests *-error.5c, which is
# how debian/tests/upstream tells them apart
error_tests = [
  'syntax-error.5c',
  'compile-error.5c',
  'unhandled-if-error.5c',
  'unhandled-try-error.5c',
]

foreach test : error_tests
  test(test, nickle,
       args: files(test),
       env: test_env,
       should_fail: true
      )
endforeach

test('expr-error', nickle,
     args: ['-e', 'int x = ;', '-e', 'exit (0);'],
     env: test_env,
     should_fail: true
    )

install_data(files(tests + error_tests + extra_files), install_dir: nickle_testdir)

# These say why nickle --format must not reformat them; the tests run
# only on some targets are formatted everywhere
format_skip = ['escapetest.5c', 'syntax-error.5c', 'utf8nametest.5c']
foreach test : tests + quick_tests + error_tests + extra_files
  if test not in format_skip
    nickle_format_files += files(test)
  endif
endforeach
foreach test : ['datelimittest.5c', 'extensiontest.5c']
  if test not in tests
    nickle_format_files += files(test)
  endif
endforeach
