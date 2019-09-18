**# Node Ecosystem**

**_## Best Practices_** (Links to an external site.)

Don’t exit with a non-zero error code unless you really mean it. Except for uninstall scripts, this will cause the **npm** action to fail, and potentially be rolled back. If the failure is minor or only will prevent some optional features, then it’s better to just print a warning and exit successfully.

Try not to use scripts to do what **npm** can do for you. Read through **package.json** (Links to an external site.) to see all the things that you can specify and enable by simply describing your package appropriately. In general, this will lead to a more robust and consistent state.

Inspect the env to determine where to put things. For instance, if the **npm_config_binroot** environment variable is set to /home/user/bin, then don’t try to install executables into /usr/local/bin. The user probably set it up that way for a reason.

Don’t prefix your script commands with “sudo”. If root permissions are required for some reason, then it’ll fail with that error, and the user will sudo the **npm** command in question.

Don’t use install. Use a .gyp file for compilation, and prepublish for anything else. You should almost never have to explicitly set a preinstall or install script. If you are doing this, please consider if there is another option. The only valid use of install or preinstall scripts is for compilation which must be done on the target architecture

**# What is V8?**
V8 is Google’s open source high-performance JavaScript and WebAssembly engine, written in C++. It is used in Chrome and in **Node.js**, among others. It implements ECMAScript and WebAssembly, and runs on Windows 7 or later, macOS 10.12+, and Linux systems that use x64, IA-32, ARM, or MIPS processors. V8 can run standalone, or can be embedded into any C++ application.
