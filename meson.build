project('singularity-polkit-agent', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0',
)

i18n = import('i18n')
subdir('po')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  # Dependencies
  sit_dep = dependency('sit-1')
  polkit_gobject_dep = dependency('polkit-gobject-1')
  polkit_agent_dep = dependency('polkit-agent-1')

  # libsingularity dependency
  if meson.is_subproject()
    libsingularity_subproj = subproject('libsingularity')
    libsingularity_dep = libsingularity_subproj.get_variable('libsingularity_dep')
  else
    libsingularity_dep = dependency('singularity-1.0')
  endif

  agent_sources = files(
    'legacy/src/main.vala',
    'legacy/src/agent.vala',
    'legacy/src/auth_flow.vala',
    'legacy/src/fingerprint.vala',
  )

  helper_sources = files(
    'legacy/src/helper_main.vala',
    'legacy/src/auth_dialog.vala',
  )

  executable('singularity-polkit-agent',
    sources: agent_sources,
    vala_args: [
      '--pkg=polkit-agent-1',
      '--pkg=polkit-gobject-1',
      '--pkg=posix',
    ],
    c_args: [
      '-DPOLKIT_AGENT_I_KNOW_API_IS_SUBJECT_TO_CHANGE',
      '-DGETTEXT_PACKAGE="singularity-polkit-agent"',
    ],
    dependencies: [
      polkit_gobject_dep,
      polkit_agent_dep,
    ],
    install: true,
    install_dir: get_option('libexecdir')
  )

  executable('singularity-polkit-auth-helper',
    sources: helper_sources,
    vala_args: [
      '--pkg=posix',
      '--pkg=gio-unix-2.0',
    ],
    c_args: [
      '-DGETTEXT_PACKAGE="singularity-polkit-agent"',
    ],
    dependencies: [
      sit_dep,
      dependency('gio-unix-2.0'),
      libsingularity_dep,
    ],
    install: true,
    install_dir: get_option('libexecdir')
  )
else
  programs = {
    'singularity-polkit-agent': get_option('foundation_agent'),
    'singularity-polkit-auth-helper': get_option('foundation_helper'),
    'cpak-ui-sinty': get_option('foundation_cpak_ui'),
  }
  foreach name, binary : programs
    directory = name == 'cpak-ui-sinty' ? get_option('prefix') / 'libexec' / 'cpak' / 'ui' : get_option('libexecdir')
    if binary == ''
      foundationc = find_program('foundationc')
      headers = run_command('pkg-config', '--cflags-only-I', 'gobject-2.0',
        check: true).stdout().strip()
      build_env = environment()
      build_env.prepend('CPATH', headers.replace('-I', '').replace(' ', ':'))
      run_command('foundation', 'package', 'prepare', meson.current_source_dir(), check: true)
      custom_target(name,
        output: name,
        command: [foundationc, 'build', meson.current_source_dir() / name,
                  '--backend', 'llvm', '--native-link', 'sinty-system-core', '-o', '@OUTPUT@'],
        env: build_env,
        build_always_stale: true,
        build_by_default: true,
        install: true,
        install_dir: directory
      )
    else
      install_data(binary,
        rename: name,
        install_mode: 'rwxr-xr-x',
        install_dir: directory
      )
    endif
  endforeach
endif
