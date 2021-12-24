After building tcc you are presented with `libtcc` and `libtcc1` files.

`libtcc` needs to be linked to your main program. On some non-win32 platforms linking additionally `dl` and/or `pthread` may be required.

`libtcc1` needs to be placed along your program's executable. This file is used by tcc to compile scripts. You can add more directories with `tcc_add_library_path` or `TccWrapper::AddLibraryPath`.