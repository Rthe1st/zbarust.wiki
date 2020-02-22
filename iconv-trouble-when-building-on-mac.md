If you're on mac and see errors like this when building:
```
= note: Undefined symbols for architecture x86_64:
            "_iconv", referenced from:
                _qr_code_data_list_extract_text in libzbarust-a00a2ec86a80e711.rlib(libzbar_la-qrdectxt.o)
            "_iconv_open", referenced from:
                _qr_code_data_list_extract_text in libzbarust-a00a2ec86a80e711.rlib(libzbar_la-qrdectxt.o)
            "_iconv_close", referenced from:
                _qr_code_data_list_extract_text in libzbarust-a00a2ec86a80e711.rlib(libzbar_la-qrdectxt.o)
          ld: symbol(s) not found for architecture x86_64
          clang: error: linker command failed with exit code 1 (use -v to see invocation)
```

Then the problem might be that the build is trying to link to the wrong iconv lib
See https://stackoverflow.com/a/57734435/5832565
