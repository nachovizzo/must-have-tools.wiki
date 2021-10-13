# Must have installed tools in GNU/Linux to be a real roboticist

_Note 1:_ If you plan to use Windows(not the best idea) you should first follow [**these instructions**](./Windows), and then come back to this wiki.

_Note 2:_ This guide assumes that you have installed an Ubuntu 20.04 distribution on your machine.

After you have a working Ubuntu you can start reading this guide.

[[_TOC_]]

## Things you _must_ have

<details>
<summary>ssh-keys</summary>

### ssh-keys

Your life will be much easier if you spend 2 minutes setting up your ssh-keys to easily access your git repositories. The detailed guide can be found in [How to install shh-keys on Gitlab](https://gitlab.igg.uni-bonn.de/help/ssh/README#generating-a-new-ssh-key-pair)

#### Generating a new SSH key pair

To create a new SSH key pair:

1. Open a terminal on Linux
2. Generate a new ED25519 SSH key pair:

   ```shell
   ssh-keygen -t ed25519 -C "email@example.com"
   ```

   Or, if you want to use RSA:

   ```shell
   ssh-keygen -o -t rsa -b 4096 -C "email@example.com"
   ```

   The `-C` flag adds a comment in the key in case you have multiple of them and want to tell which is which. It is optional.

3. Next, you will be prompted to input a file path to save your SSH key pair to. If you don't already have an SSH key pair and aren't generating a [deploy key](#deploy-keys), use the suggested path by pressing Enter. Using the suggested path will normally allow your SSH client to automatically use the SSH key pair with no additional configuration.

   If you already have an SSH key pair with the suggested file path, you will need to input a new file path and [declare what host](#working-with-non-default-ssh-key-pair-paths) this SSH key pair will be used for in your `~/.ssh/config` file.

4. Once the path is decided, you will be prompted to input a password to secure your new SSH key pair. It's a best practice to use a password, but it's not required and you can skip creating it by pressing Enter twice.

   If, in any case, you want to add or change the password of your SSH key pair, you can use the `-p` flag:

   ```shell
   ssh-keygen -p -o -f <keyname>
   ```

Now, it's time to add the newly created public key to your GitLab account.

#### Adding an SSH key to your GitLab account

1. Copy your **public** SSH key to the clipboard by using one of the commands below depending on your Operating System:

**WSL / GNU/Linux (requires the xclip package):**

```shell
xclip -sel clip < ~/.ssh/id_ed25519.pub
```

You can also open the key in a graphical editor and copy it from there, but be careful not to accidentally change anything.
</details>

<details>
<summary>The right toolset</summary>

### The right toolset

While we can spend years discussing which are the "best" tools for working, here is the **bare minimum** set of tools you will need to work in our lab. The choice of these tools is backed up by my personal and professional experience, both, in academia and in industry.

My hope is that you also spend quite a lot of time searching around which is the best toolset that fits you. Most people usually underestimate this fact, and by the time they enter the job market or Academia, it's probably too late to spend time to improve your tools. It's actually quite straightforward if your tools suck, you suck, go ahead and invest the right amount of time now that you probably have it.

- **git** `sudo apt install git`
- **build tools** `sudo apt install build-essential`
- **cmake** `sudo apt install cmake`
- **cppcheck** `sudo apt install cppcheck`
- **clang-tools** `sudo apt install clang-format clang-tidy clangd`

In short, you could install all the necessary packages with the following command:

```shell
sudo apt update
sudo apt install git build-essential cmake cppcheck clang-format clang-tidy clangd
```

**NOTE2:** If you are using Ubuntu 20.04 (that will be released by end of April 2020) you can skip this step
</details>

<details>
<summary> Modern text editors</summary>

### Modern text editors

- [**Visual Studio Code**](https://code.visualstudio.com/) _This is the one we use internally_
- [Sublime Text](https://www.sublimetext.com/)

**How to install on Linux?** Couldn't be easier:

_NOTE_ If you are running Windows using `WSL` you can skip this step

```shell
sudo snap install code --classic
```

#### Visual Studio Code extensions

Visual studio is an open-source and great tool, that will allow you to do anything you need, from editing C++ or python code to write your LaTeX documents, all using the same editor and with the same settings. This is the de-factor in both industry and research. IDEs were popular some years ago, but not anymore.

Even when vscode is a powerful tool, you will need to install some extensions to make it more user-friendly. I would recommend to you to briefly take a look at the extensions web page before installing it, you can simply find this by googling the name + vscode

**Too lazy to install all manually?** Just run this script: [install_vs_code_extensions](scripts/install_vs_code_extensions.sh)

Visual Studio Code Extension Summary

##### C+C++

| Name   | How to install: Ctrl + p and type                   |
| ------ | --------------------------------------------------- |
| C/C++  | `ext install ms-vscode.cpptools`                    |
| clangd | `ext install llvm-vs-code-extensions.vscode-clangd` |

##### CMake

| Name               | How to install: Ctrl + p and type      |
| ------------------ | -------------------------------------- |
| CMake              | `ext install twxs.cmake`               |
| CMake Tools Helper | `ext install ms-vscode.cmake-tools`    |
| CMake format       | `ext install cheshirekow.cmake-format` |

##### Markdown

| Name                | How to install: Ctrl + p and type            |
| ------------------- | -------------------------------------------- |
| Markdown all in one | `ext install yzhang.markdown-all-in-one`     |
| Markdown lint       | `ext install DavidAnson.vscode-markdownlint` |

##### Visual Studio Settings

You should spend some time on your own settings, but with respect to the C++ part, I'd recommend that you use the following settings(also available [here](./scripts/settings.json)):

```json
{
  /*-------------------- GLOBAL EDITOR CONFIGURATIONS -------------------------*/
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
    "--compile-commands-dir=build/"
  ],
}
```
</details>

<details>
<summary>  clang-tools config files</summary>

### clang-tools config files

If you want to use the same configuration files that we use and the `hw_bot` use you can copy-paste these files into your repository:

- [clang-format](clang-tools/.clang-format)
- [clang-tidy](clang-tools/.clang-tidy)
</details>
