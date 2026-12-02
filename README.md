## About This Package

This package is a collection of Python developer tools for common programming tasks. Ideal for small scripts, utilities, and command-line tools and applications. The tools are classified into three categories:

| Module | Description |
| ---- | --- |
| colors | ANSI color and formatting |
| logs | Logging capabilities |
| utils | Functions that use a powerful terminal-based user interface (TUI) for interacting with the user |

The tools provided in this package are intended to complement existing Python projects by simplifying common tasks and improving user interaction. They are particularly useful for:

(*) Small scripts and utilities
(*) One-time and temporary scripts
(*) Automation scripts
(*) Command-line applications
(*) Scientific and research programs
(*) Prototyping and experimentation

Not sure if these tools are right for you? Simply download the package and run any of the individual modules to explore their functionality. Each module includes a built-in demo that can be executed directly, without you having to do any work implementing the tools into your project.

## Terminal UI Demo
The TUI is implemented from scratch without relying on UI frameworks or libraries such as Tkinter, textual, or curses. Rendering, layout, pagination, and keyboard input is all implemented manually.

<br>

![Terminal UI resizing demo 1 gif](https://raw.githubusercontent.com/lin0m/repository_assets/main/lino_dev_tools/terminal_ui_resize_demo_1.gif)
*The key binds and page index at the bottom re-arrange based on the terminal width.*

<br>

<img src="https://raw.githubusercontent.com/lin0m/repository_assets/main/lino_dev_tools/terminal_ui_resize_demo_2.gif"
alt="Terminal UI resizing demo 2 gif" width="60%"><br>
*The visible content and number of pages adjusts based on the terminal height.*

<br>

<img src="https://raw.githubusercontent.com/lin0m/repository_assets/main/lino_dev_tools/terminal_ui_resize_demo_3.gif"
alt="Terminal UI resizing demo 3 gif" width="60%"><br>
*When the terminal is too short, a warning is displayed and keyboard inputs are ignored to avoid unintentional commands.*

<br>

<img src="https://raw.githubusercontent.com/lin0m/repository_assets/main/lino_dev_tools/terminal_ui_validation_demo.gif"
alt="Terminal UI validation demo gif" width="60%"><br>
*Custom validation functions and in-line error messages are supported.*

<br>

## Installation

### Requirements:

- Python 3.13 or newer
- MacOS or Unix-like operating system

No third-party dependencies are required. Relies exclusively on the Python standard library. MacOS is the primary development and testing platform but any Unix-like operating system may be compatible but is not offically supported or tested.

Install the package directly from GitHub using pip:

```bash
$ python3 -m pip install git+https://github.com/lin0m/lino_dev_tools.git
```

Alternatively, clone the repository and install it locally:

```bash
$ git clone https://github.com/lin0m/lino_dev_tools.git
$ cd lino_dev_tools
$ python3 -m pip install .
```

Once installed, the package modules can be imported into your Python scripts:

```bash
from lino_dev_tools import colors, logs, utils
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.