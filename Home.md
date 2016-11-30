Welcome to the Ubuntu-Command-Code wiki!

## Version Checker

**For GCC Version:** `gcc --version`

**For G++ Version:** `dpkg --list | grep compiler`

**For Sublime Version:** `subl --version`

## Installation Software

## Un-installation Software

## Compile and Run C/C++ in Sublime 3

To use this access, go to **Tools** -> **Build System** -> **New Build System** and then copy the below code and save with name **C** or **C++** with extension **.sublime-builda** extension 

`{`
    `"shell_cmd": "g++ \"${file}\" -o \"${file_path}/${file_base_name}\"",`
    `"file_regex": "^(..[^:]*):([0-9]+):?([0-9]+)?:? (.*)$",`
    `"working_dir": "${file_path}",`
    `"selector": "source.c, source.c++",`

    `"variants":`
    `[`
        `{`
            `"name": "Run",`
            `"shell_cmd": "g++ \"${file}\" -o \"${file_path}/${file_base_name}\" && \"${file_path}/${file_base_name}\""`
        `}`
    `]`
`}`

## Command Line to open software via terminal
The command to start Sublime Text: `subl`


