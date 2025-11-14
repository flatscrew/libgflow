#********************************************************************+
# Copyright 2016-2022 Daniel 'grindhold' Brendle
#
# This file is part of libgtkflow.
#
# libgtkflow is free software: you can redistribute it and/or
# modify it under the terms of the GNU Lesser General Public License
# as published by the Free Software Foundation, either
# version 3 of the License, or (at your option) any later
# version.
#
# libgtkflow is distributed in the hope that it will be
# useful, but WITHOUT ANY WARRANTY; without even the implied
# warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR
# PURPOSE. See the GNU Lesser General Public License for more details.
#
# You should have received a copy of the GNU Lesser General Public
# License along with libgtkflow.
# If not, see http://www.gnu.org/licenses/.
#*********************************************************************

project ('gflow', 'vala', 'c', meson_version: '>=0.57')

pkgconfig = import('pkgconfig')
glib = dependency('glib-2.0')
gobject = dependency('gobject-2.0')
g_ir_compiler = find_program('g-ir-compiler')

src = files([
    'gflow.vala',
    'gflow-aggregator.vala',
    'gflow-dock.vala',
    'gflow-node.vala',
    'gflow-simple-node.vala',
    'gflow-simple-sink.vala',
    'gflow-simple-source.vala',
    'gflow-sink.vala',
    'gflow-source.vala',
])

fs = import('fs')

version_file = join_paths(meson.project_source_root(), 'VERSION')
gflow_api = fs.read(version_file).strip()

gflow = library('gflow-' + gflow_api,
                src,
                dependencies: [glib, gobject],
                vala_gir: 'GFlow-' + gflow_api + '.gir',
                install: true
                )

gflow_inc = include_directories('.')

# necessary to be able to pass it to g-ir-compiler in other libs
gflow_girdir = meson.current_build_dir()

# TODO: figure out how specify gir as input
custom_target('gflow-typelib',
              command: [g_ir_compiler, '--output', '@OUTPUT@', meson.current_build_dir() + '/GFlow-' + gflow_api + '.gir',
                       '--shared-library', get_option('prefix') + '/' + get_option('libdir') + '/libgflow-'+ gflow_api +'.so'],
              output: 'GFlow-' + gflow_api + '.typelib',
              depends: gflow,
              install: true,
              install_dir: get_option('libdir') + '/girepository-1.0')

girfilename = meson.current_build_dir() + '/' + 'GFlow-' + gflow_api + '.gir'
run_command('touch', girfilename)
install_data(sources: girfilename,
              install_dir: get_option('datadir') + '/gir-1.0')

vapifilename = meson.current_build_dir() + '/' + 'gflow-' + gflow_api + '.vapi'
run_command('touch', vapifilename)
install_data(sources: vapifilename,
              install_dir: get_option('datadir') + '/vala/vapi')

headerfilename = meson.current_build_dir () + '/gflow-' + gflow_api + '.h'
run_command('touch', headerfilename)
install_headers(headerfilename,
                subdir: 'gflow-' + gflow_api)

install_data(sources: [meson.current_source_dir() + '/gflow-' + gflow_api + '.deps'],
              install_dir: get_option('datadir') + '/vala/vapi')

pkgconfig.generate(gflow,
                    subdirs: 'gflow-' + gflow_api,
                    version: gflow_api,
                    name: 'gflow',
                    filebase: 'gflow-' + gflow_api,
                    requires: ['glib-2.0', 'gobject-2.0'],
                    description: 'Flow Node Library')

if get_option('enable_valadoc')
    valadoc = find_program('valadoc')
    gflow_docs = custom_target('gflow_apidocs',
                               input: src,
                               install: true,
                               # FIXME: Installing to tmp, so the target will be built
                               #        the problem is we cannot access a subfolder of the
                               #        buildtarget via the output parameter.
                               #        Find a nicer solution
                               install_dir: '/tmp',
                               command: [valadoc, '-o', 'gflow-' + gflow_api, '--doclet', 'devhelp', '@INPUT@', '--force'],
                               output: 'gflow-' + gflow_api)
      install_subdir(meson.current_build_dir() + '/gflow-' + gflow_api,
                     install_dir: get_option('datadir') + '/devhelp/books',
                     )
endif
