 <!--
 @file      home.md
 @author    Ignacio Vizzo     [ivizzo@uni-bonn.de]

 Copyright (c) 2019 Ignacio Vizzo, all rights reserved -->

# Must-have installed tools in GNU/Linux to be a real roboticist :sunglasses:

_Note 1:_ If you plan to use Windows(not the best idea) you should first follow
**[this instructions](./Windows)**, and then come back to this wiki.

_Note 2:_ This guide assume that you have installed an Ubuntu 18.04 distribution
on your machine. You can find more details on how to install Ubuntu 18.04 here:
[How to Install Ubuntu 18.04 Bionic Beaver][install_ubuntu]

After you have a working Ubuntu 18.04 you can start reading this guide.

<!-- pagebreak -->

- [Must-have installed tools in GNU/Linux to be a real roboticist :sunglasses:](#must-have-installed-tools-in-gnulinux-to-be-a-real-roboticist-sunglasses)
  - [What to do after installing GNU/Linux](#what-to-do-after-installing-gnulinux)
    - [ssh-keys](#ssh-keys)
      - [Generating a new SSH key pair](#generating-a-new-ssh-key-pair)
      - [Adding an SSH key to your GitLab account](#adding-an-ssh-key-to-your-gitlab-account)
  - [Things you _must_ have](#things-you-must-have)
    - [The right toolset](#the-right-toolset)
    - [Modern text editors](#modern-text-editors)
      - [Visual Studio Code extensions](#visual-studio-code-extensions)
        - [C+C++](#cc)
        - [CMake](#cmake)
        - [Markdown](#markdown)
        - [Visual Studio Live Share Features](#visual-studio-live-share-features)
      - [Visual Studio Settings](#visual-studio-settings)
    - [clang-tools config files](#clang-tools-config-files)

## What to do after installing GNU/Linux

<details>
<summary>ssh-keys</summary>

### ssh-keys

Your life will be much easier if you spend 2 minutes setting up your ssh-keys to
easily access your git repositories.
The detailed guide can be found in: [How to install shh-keys on Gitlab][ssh_keys]

#### Generating a new SSH key pair

To create a new SSH key pair:

1. Open a terminal on Linux
1. Generate a new ED25519 SSH key pair:

   ```bash
   ssh-keygen -t ed25519 -C "email@example.com"
   ```

   Or, if you want to use RSA:

   ```bash
   ssh-keygen -o -t rsa -b 4096 -C "email@example.com"
   ```

   The `-C` flag adds a comment in the key in case you have multiple of them and
   want to tell which is which. It is optional.

1. Next, you will be prompted to input a file path to save your SSH key pair to.
   If you don't already have an SSH key pair and aren't generating a [deploy
   key](#deploy-keys), use the suggested path by pressing <kbd>Enter</kbd>.
   Using the suggested path will normally allow your SSH client to automatically
   use the SSH key pair with no additional configuration.

   If you already have an SSH key pair with the suggested file path, you will
   need to input a new file path and [declare what
   host](#working-with-non-default-ssh-key-pair-paths) this SSH key pair will be
   used for in your `~/.ssh/config` file.

1. Once the path is decided, you will be prompted to input a password to secure
   your new SSH key pair. It's a best practice to use a password, but it's not
   required and you can skip creating it by pressing <kbd>Enter</kbd> twice.

   If, in any case, you want to add or change the password of your SSH key pair,
   you can use the `-p` flag:

   ```bash
   ssh-keygen -p -o -f <keyname>
   ```

Now, it's time to add the newly created public key to your GitLab account.

#### Adding an SSH key to your GitLab account

1. Copy your **public** SSH key to the clipboard by using one of the commands
   below depending on your Operating System:

**WSL / GNU/Linux (requires the xclip package):**

```bash
xclip -sel clip < ~/.ssh/id_ed25519.pub
```

You can also open the key in a graphical editor and copy it from there, but be
careful not to accidentally change anything.

</details>

## Things you _must_ have

### The right toolset

While we can spend years discussing which are the "best" tools for working, here
is the **bare minimum** set of tools you will need to work in our lab. The
choice of theese tools is backed up from my personal and professional
experience, both, in academia and in industry.

My hope is that you also spend quite a lot of time seraching around which is the
best toolset that fits for you. Most people usually underestimate this fact, and
by the time the enter the job market or the Academia, it's probably too late to
spend time to improve your tools. It's actually quite straightforward, if your
tools suck, you suck, go ahead and invest the right amount of time now that you
probably have it.

- **git** `sudo apt install git`
- **build tools** `sudo apt install build-essential`
- **cmake** `sudo apt install cmake`
- **cppcheck** `sudo apt install cppcheck`
- **clang-tools** [run this script](./scripts/install_llvm_toolchain.sh)

In short you could install all the necessary packages with the following
command:

```sh
sudo apt update
sudo apt install git build-essential cmake cppcheck
```

And then run [install_llvm_toolchain.sh](./scripts/install_llvm_toolchain.sh)

**NOTE:** I actually having to run this script, but the clang-tools shipped with
the Ubuntu 18.04 official repositories is quite old(version _6_ while the latest
is _10_). This shouldn't be a problem, but we need the latest version of the
`clang-tools` to make **your** life easier, this is optional but highly
reccomended.

**NOTE2:** If you are using Ubuntu 20.04 (that will be released by
end of April 2020) you can skip this step

### Modern text editors

- [**Visual Studio Code**](https://code.visualstudio.com/) _This is the one we use internally_
- [Sublime Text](https://www.sublimetext.com/)

**How to install on Linux?** Couldn't be more easy:

_NOTE_ If you are running Windows using `WSL` you can skip this step

```sh
sudo snap install code --classic
```

#### Visual Studio Code extensions

Visual studio is an open-source and great tool, that will allow you to anything
you need, from editing C++ or python code to write your LaTeX documents, all
using the same editor and with the same settings. This is the de-factor on both
industry and research. IDEs were popular some years ago, but not anymore.

Even when vscode is a powerfully you will need to install some extensions to
make it more user-friendly. I would recommend to you to briefly take a look to
the extensions web page before installing it, you can simply find this by
googling the name + vscode

**Too lazy to install all manually?** Just run this
script: [install_vs_code_extensions](scripts/install_vs_code_extensions.sh)

<details>
<summary>Visual Studio Code Extension Summary</summary>

##### C+C++

| Name          | How to install: <kbd>Ctrl</kbd> + <kbd>p</kbd> and type |
| ------------- | ------------------------------------------------------- |
| C/C++         | `ext install ms-vscode.cpptools`                        |
| C/C++ Flylint | `ext install jbenden.c-cpp-flylint`                     |
| clangd        | `ext install llvm-vs-code-extensions.vscode-clangd`     |

##### CMake

| Name               | How to install: <kbd>Ctrl</kbd> + <kbd>p</kbd> and type |
| ------------------ | ------------------------------------------------------- |
| CMake              | `ext install twxs.cmake`                                |
| CMake Tools Helper | `ext install ms-vscode.cmake-tools`                     |
| CMake format       | `ext install cheshirekow.cmake-format`                  |

##### Markdown

| Name                      | How to install: <kbd>Ctrl</kbd> + <kbd>p</kbd> and type    |
| ------------------------- | ---------------------------------------------------------- |
| Markdown all in one       | `ext install yzhang.markdown-all-in-one`                   |
| Markdown lint             | `ext install DavidAnson.vscode-markdownlint`               |
| Markdown preview enhanced | `ext install shd101wyy.markdown-preview-enhanced`          |
| Markdown table format     | `ext install TomasHubelbauer.vscode-markdown-table-format` |

##### Visual Studio Live Share Features

| Name             | How to install: <kbd>Ctrl</kbd> + <kbd>p</kbd> and type |
| ---------------- | ------------------------------------------------------- |
| VsLiveShare Pack | `ext install ms-vsliveshare.vsliveshare-pack`           |
| VsLiveShare Chat | `ext install karigari.chat`                             |

</details>

<!-- pagebreak -->

#### Visual Studio Settings

You should spend some time on your own settings, but respect to the C++ part,
I'd reccomend that you use the following settings(also available [here](./scripts/settings.json)):

```json
{
  /*-------------------- GLOBAL EDITOR CONFIGURATIONS -------------------------*/
  "editor.minimap.enabled": false,
  "editor.formatOnType": true,
  "editor.formatOnPaste": true,
  "editor.formatOnSave": true,
  /*----------------------------- C++ STUFF ----------------------------------*/
  "C_Cpp.autocomplete": "Disabled",
  "C_Cpp.formatting": "Disabled",
  "C_Cpp.errorSquiggles": "Disabled",
  "C_Cpp.intelliSenseEngine": "Disabled",
  //clangd
  "clangd.arguments": [
    "--background-index",
    "--clang-tidy",
    "--header-insertion=never",
    "--suggest-missing-includes",
    "--compile-commands-dir=./build/"
  ],
  //cppcheck
  "c-cpp-flylint.clang.enable": false,
  "c-cpp-flylint.flexelint.enable": false,
  "c-cpp-flylint.cppcheck.enable": true,
  "c-cpp-flylint.cppcheck.inconclusive": true,
  "c-cpp-flylint.cppcheck.verbose": true
}
```

### clang-tools config files

If you want to use the same configuration files that we use and the `hw_bot` use
you can copy paste this files into your repository:

- [clang-format](clang-tools/.clang-format)
- [clang-tidy](clang-tools/.clang-tidy)

[install_ubuntu]: https://howtoubuntu.org/how-to-install-ubuntu-18-04-bionic-beaver
[ssh_keys]: https://gitlab.igg.uni-bonn.de/help/ssh/README#generating-a-new-ssh-key-pair
