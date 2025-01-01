If you want to add your own features and help with the project, then you are very welcome to do so! If you are working in VSCode you might find these files useful:

**Makefile** (inside build folder):
```makefile
default:
	@echo Building project...
	ninja && game.exe

on:
	@echo Clang-tidy enabled
	cmake -GNinja -DENABLE_CLANG_TIDY=ON ..

off:
	@echo Clang-tidy disabled
	cmake -GNinja -DENABLE_CLANG_TIDY=OFF ..

deb:
	@echo changed to "Debug" mode
	cmake -DCMAKE_BUILD_TYPE=Debug ..

rel:
	@echo changed to "Release" mode
	cmake -DCMAKE_BUILD_TYPE=Release ..

tidy:
	@echo Using clang-tidy
	clang-tidy -p ./ ../common/PCH.cpp $$(find ../source -name '*.cpp') ../main.cpp -checks=* -header-filter='^$$'

fix:
	@echo Using clang-tidy AND fixing code
	clang-tidy -p ./ ../common/PCH.cpp $$(find ../source -name '*.cpp') ../main.cpp -checks=* -header-filter='^$$' -fix

cloc:
	cloc ../library
```

**settings.json**:
```json
{
    "files.exclude": {
        ".gitignore": true,
        "LICENSE": true,
        "*.md": false,
        "**/.cache": false,
        "**/.vscode": false,
        "**/build": false,
    }
}
```

**c_cpp_properties.json**:
```json
{
    "configurations": [
        {
            "name": "Windows",
            "includePath": [
                "${workspaceFolder}/**",
                "C:/raylib",
                "${workspaceFolder}/library/include",
                "${workspaceFolder}/example/common",
                "${workspaceFolder}/thirdparty/include"
            ],
            "cStandard": "c11",
            "cppStandard": "c++17"
        }
    ],
    "version": 4
}
```