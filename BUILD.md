# AntForm build targets

| Target | Script | Wired depends | Calls | Tools | Files | Default input | Description |
|---|---|---|---|---|---|---|---|
| `make` | `make.sh` | - | - | dirname, do_download, do_jar, do_native, find_graal, java, mkdir, or, rm | $APP.jar, AntForm.java, build.xml, build/manifest.txt | - | Build helper for AntForm (Linux, macOS, MSYS2/Git-Bash on Windows). ./make.sh download   download Apache Ant + Oracle GraalVM into ./tools ./make.sh jar        compile AntForm.java -> antform.jar ./make.sh native     compile antform.jar -> native binary ./antform  (needs GraalVM) ./make.sh run [...]  run antform.jar ./make.sh all        download (if GraalVM is missing) + jar + native ./make.sh clean Native image on Windows also needs the MSVC build tools: start your shell from an "x64 Native Tools Command Prompt" (e.g.  msys2_shell.cmd -use-full-path). |
| `runsh2ant` | `runsh2ant.sh` | - | - | python | ./build.xml, sh2ant.py | - | Runs runsh2ant.sh |
