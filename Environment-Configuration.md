## Table of Contents
- [Installing Python on Windows](#1-installing-python-on-windows)
  - [Download the latest installer](#11-download-the-latest-installer)
  - [Run the Installer](#12-run-the-installer)
  - [Verify Installation](#13-verify-installation)
- [Installing Python on MacOS](#2-installing-python-on-macos)
  - [Download the latest installer](#21-download-the-latest-installer)
  - [Open the DMG file and follow the installation prompts](#22-open-the-dmg-file-and-follow-the-installation-prompts)
  - [Add Python to PATH if needed](#23-add-python-to-path-if-needed-most-installers-automatically-configure-your-path)
  - [Using Homebrew (Recommended for Advanced Users)](#using-homebrew-recommended-for-advanced-users)
    - [Install Homebrew](#1-install-homebrew)
    - [Install Python via Homebrew](#2-install-python-via-homebrew)
    - [Verify](#3-verify)
- [Installing Python on Linux](#3-installing-python-on-linux)
  - [Check the current version](#31-depending-on-your-distribution-python-may-already-be-installed-check-the-current-version)
  - [Install Python via package manager](#32-if-not-installed-use-your-distros-package-manager)
- [Virtual Environments (Recommended for Each Project)](#virtual-environments-recommended-for-each-project)
  - [Create a virtual environment](#1-create-a-virtual-environment)
  - [Activate the environment](#2-activate-the-environment)
  - [Deactivate the environment](#3-deactivate-the-environment)


# 1. Installing Python on Windows

#### 1.1 **Download the latest installer**
   [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)

#### 1.2 **Run the Installer**
   - Check the box for **"Add Python to PATH"** during the installation process.
   - Follow the on-screen instructions to complete the installation.

#### 1.3 **Verify Installation**
```
python --version
```
or
```
py --version
```

# 2. Installing Python on MacOS
#### 2.1 **Download the latest installer**
   [https://www.python.org/downloads/macos/](https://www.python.org/downloads/macos/)

#### 2.2 **Open the DMG file and follow the installation prompts.**

#### 2.3 **Add Python to PATH if needed (most installers automatically configure your PATH).**

## Using Homebrew (Recommended for Advanced Users)
#### 1. **Install Homebrew**
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### 2. **Install Python via Homebrew**
```
brew update
brew install python
```

#### 3. **Verify**
```
python3 --version
```

# 3. Installing Python on Linux
#### 3.1 **Depending on your distribution, Python may already be installed. Check the current version**
```
python3 --version
```

#### 3.2 **If not installed, use your distro’s package manager**
- **Debian/Ubuntu**
```
sudo apt-get update
sudo apt-get install python3 python3-pip
```

- **Fedora/Red Hat**
```
sudo dnf install python3 python3-pip
```

- **Arch Linux**
```
sudo pacman -S python python-pip
```

# Virtual Environments (Recommended for Each Project)
#### 1. **Create a virtual environment**
```
# For Python 3.x
python3 -m venv myenv
```
#### 2. **Activate the environment**
- **Windows**
```
.\myenv\Scripts\activate
```
- **MacOS & Linux**
```
source myenv/bin/activate
```
#### 3. **Deactivate the environment**
```
deactivate
```
