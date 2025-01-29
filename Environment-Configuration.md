## 1. Installing Python on Windows

1.1 Download the latest installer from
   [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)

1.2 **Run the Installer**:
   - Check the box for **"Add Python to PATH"** during the installation process.
   - Follow the on-screen instructions to complete the installation.

1.3 **Verify Installation**:
```
python --version
```
or
```
py --version
```

## 2. Installing Python on Windows
2.1 Download the latest installer from https://www.python.org/downloads/macos/.





<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's your <strong>Markdown</strong> documentation for <strong>Environment Configuration</strong> with support for <strong>Windows, Mac, and Linux</strong>, including methods for managing multiple Python versions effectively.</p>
<hr>
<pre><code class="language-markdown"># Environment Configuration

Setting up your Python environment correctly is crucial for smooth development. This guide will walk you through installing Python on **Windows, macOS, and Linux**, along with methods for managing multiple Python versions.

## Installing Python

### Windows

#### 1. Using the Official Installer
- Download Python from the official [Python website](https://www.python.org/downloads/).
- Run the installer and **check** the option **"Add Python to PATH"**.
- Click **Install Now**.

#### 2. Verifying Installation
Open **Command Prompt** or **PowerShell** and run:

```sh
python --version
</code></pre>
<p>If Python is not found, restart your system and try again.</p>
<h3>macOS</h3>
<h4>1. Using Homebrew (Recommended)</h4>
<p>Homebrew is the best way to install Python on macOS.</p>
<ul>
<li>
<p>Install Homebrew (if not installed):</p>
<pre><code class="language-sh">/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
</code></pre>
</li>
<li>
<p>Install Python:</p>
<pre><code class="language-sh">brew install python
</code></pre>
</li>
<li>
<p>Verify installation:</p>
<pre><code class="language-sh">python3 --version
</code></pre>
</li>
</ul>
<h4>2. Using the Official Installer</h4>
<ul>
<li>Download Python from <a href="https://www.python.org/downloads/mac-osx/">python.org</a>.</li>
<li>Open the <code inline="">.pkg</code> file and follow the installation steps.</li>
</ul>
<h3>Linux</h3>
<h4>1. Using APT (Debian/Ubuntu)</h4>
<pre><code class="language-sh">sudo apt update
sudo apt install python3 python3-pip
</code></pre>
<h4>2. Using DNF (Fedora)</h4>
<pre><code class="language-sh">sudo dnf install python3 python3-pip
</code></pre>
<h4>3. Using Pacman (Arch Linux)</h4>
<pre><code class="language-sh">sudo pacman -S python python-pip
</code></pre>
<h4>4. Verifying Installation</h4>
<pre><code class="language-sh">python3 --version
</code></pre>
<hr>
<h2>Managing Multiple Python Versions</h2>
<p>When working on multiple projects, you may need different Python versions. Below are the best tools for managing multiple versions:</p>
<h3>Windows</h3>
<h4>1. Using <code inline="">py</code> (Built-in)</h4>
<p>Windows includes a built-in Python launcher, allowing multiple versions to coexist.</p>
<ul>
<li>
<p>List installed versions:</p>
<pre><code class="language-sh">py -0
</code></pre>
</li>
<li>
<p>Run a specific version:</p>
<pre><code class="language-sh">py -3.9
</code></pre>
</li>
</ul>
<h4>2. Using <code inline="">pyenv-win</code> (Recommended)</h4>
<p><code inline="">pyenv-win</code> is a Windows port of <code inline="">pyenv</code>, useful for managing multiple versions.</p>
<ul>
<li>
<p>Install <code inline="">pyenv-win</code>:</p>
<pre><code class="language-sh">curl -fsSL https://pyenv.run | bash
</code></pre>
</li>
<li>
<p>Restart your terminal, then install a Python version:</p>
<pre><code class="language-sh">pyenv install 3.11.4
pyenv global 3.11.4
</code></pre>
</li>
<li>
<p>List available versions:</p>
<pre><code class="language-sh">pyenv versions
</code></pre>
</li>
</ul>
<h3>macOS &amp; Linux</h3>
<h4>1. Using <code inline="">pyenv</code> (Recommended)</h4>
<p><code inline="">pyenv</code> allows seamless version management.</p>
<ul>
<li>
<p>Install dependencies:</p>
<p><strong>Ubuntu/Debian:</strong></p>
<pre><code class="language-sh">sudo apt install -y make build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
</code></pre>
<p><strong>macOS:</strong></p>
<pre><code class="language-sh">brew install pyenv
</code></pre>
</li>
<li>
<p>Install <code inline="">pyenv</code>:</p>
<pre><code class="language-sh">curl https://pyenv.run | bash
</code></pre>
</li>
<li>
<p>Add <code inline="">pyenv</code> to your shell:</p>
<pre><code class="language-sh">echo 'export PYENV_ROOT="$HOME/.pyenv"' &gt;&gt; ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' &gt;&gt; ~/.bashrc
echo 'eval "$(pyenv init --path)"' &gt;&gt; ~/.bashrc
source ~/.bashrc
</code></pre>
</li>
<li>
<p>Install and use a Python version:</p>
<pre><code class="language-sh">pyenv install 3.10.6
pyenv global 3.10.6
</code></pre>
</li>
</ul>
<h4>2. Using <code inline="">conda</code> (Alternative)</h4>
<p><code inline="">conda</code> is useful for scientific computing and virtual environments.</p>
<ul>
<li>
<p>Install <a href="https://docs.conda.io/en/latest/miniconda.html">Miniconda</a> or <a href="https://www.anaconda.com/">Anaconda</a>.</p>
</li>
<li>
<p>Create a new environment with a specific Python version:</p>
<pre><code class="language-sh">conda create --name py39 python=3.9
conda activate py39
</code></pre>
</li>
<li>
<p>List installed versions:</p>
<pre><code class="language-sh">conda env list
</code></pre>
</li>
</ul>
<hr>
<h2>Summary</h2>

OS | Recommended Python Installer | Multiple Version Manager
-- | -- | --
Windows | Python Installer, py launcher | pyenv-win
macOS | Homebrew | pyenv, conda
Linux | APT/DNF/Pacman | pyenv, conda


<p>Using these tools ensures a smooth Python development experience across different operating systems.</p>
<hr>
<pre><code>
This Markdown documentation provides **step-by-step** setup instructions and **code examples** while keeping the content well-structured for your GitHub wiki.

Let me know which topic you'd like next! 🚀
</code></pre></body></html><!--EndFragment-->
</body>
</html>
Here's your **Markdown** documentation for **Environment Configuration** with support for **Windows, Mac, and Linux**, including methods for managing multiple Python versions effectively.

---

```markdown
# Environment Configuration

Setting up your Python environment correctly is crucial for smooth development. This guide will walk you through installing Python on **Windows, macOS, and Linux**, along with methods for managing multiple Python versions.

## Installing Python

### Windows

#### 1. Using the Official Installer
- Download Python from the official [Python website](https://www.python.org/downloads/).
- Run the installer and **check** the option **"Add Python to PATH"**.
- Click **Install Now**.

#### 2. Verifying Installation
Open **Command Prompt** or **PowerShell** and run:

```sh
python --version
```

If Python is not found, restart your system and try again.

### macOS

#### 1. Using Homebrew (Recommended)
Homebrew is the best way to install Python on macOS.

- Install Homebrew (if not installed):
  
  ```sh
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```

- Install Python:

  ```sh
  brew install python
  ```

- Verify installation:

  ```sh
  python3 --version
  ```

#### 2. Using the Official Installer
- Download Python from [[python.org](https://www.python.org/downloads/mac-osx/)](https://www.python.org/downloads/mac-osx/).
- Open the `.pkg` file and follow the installation steps.

### Linux

#### 1. Using APT (Debian/Ubuntu)
  
```sh
sudo apt update
sudo apt install python3 python3-pip
```

#### 2. Using DNF (Fedora)
  
```sh
sudo dnf install python3 python3-pip
```

#### 3. Using Pacman (Arch Linux)
  
```sh
sudo pacman -S python python-pip
```

#### 4. Verifying Installation

```sh
python3 --version
```

---

## Managing Multiple Python Versions

When working on multiple projects, you may need different Python versions. Below are the best tools for managing multiple versions:

### Windows

#### 1. Using `py` (Built-in)
Windows includes a built-in Python launcher, allowing multiple versions to coexist.

- List installed versions:

  ```sh
  py -0
  ```

- Run a specific version:

  ```sh
  py -3.9
  ```

#### 2. Using `pyenv-win` (Recommended)
`pyenv-win` is a Windows port of `pyenv`, useful for managing multiple versions.

- Install `pyenv-win`:

  ```sh
  curl -fsSL https://pyenv.run | bash
  ```

- Restart your terminal, then install a Python version:

  ```sh
  pyenv install 3.11.4
  pyenv global 3.11.4
  ```

- List available versions:

  ```sh
  pyenv versions
  ```

### macOS & Linux

#### 1. Using `pyenv` (Recommended)
`pyenv` allows seamless version management.

- Install dependencies:

  **Ubuntu/Debian:**
  ```sh
  sudo apt install -y make build-essential libssl-dev zlib1g-dev \
  libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
  libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
  ```

  **macOS:**
  ```sh
  brew install pyenv
  ```

- Install `pyenv`:

  ```sh
  curl https://pyenv.run | bash
  ```

- Add `pyenv` to your shell:
  
  ```sh
  echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
  echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
  echo 'eval "$(pyenv init --path)"' >> ~/.bashrc
  source ~/.bashrc
  ```

- Install and use a Python version:

  ```sh
  pyenv install 3.10.6
  pyenv global 3.10.6
  ```

#### 2. Using `conda` (Alternative)
`conda` is useful for scientific computing and virtual environments.

- Install [[Miniconda](https://docs.conda.io/en/latest/miniconda.html)](https://docs.conda.io/en/latest/miniconda.html) or [[Anaconda](https://www.anaconda.com/)](https://www.anaconda.com/).
- Create a new environment with a specific Python version:

  ```sh
  conda create --name py39 python=3.9
  conda activate py39
  ```

- List installed versions:

  ```sh
  conda env list
  ```

---

## Summary

| OS        | Recommended Python Installer | Multiple Version Manager |
|-----------|----------------------------|--------------------------|
| **Windows** | Python Installer, `py` launcher | `pyenv-win` |
| **macOS**  | Homebrew | `pyenv`, `conda` |
| **Linux**  | APT/DNF/Pacman | `pyenv`, `conda` |

Using these tools ensures a smooth Python development experience across different operating systems.

---
```

This Markdown documentation provides **step-by-step** setup instructions and **code examples** while keeping the content well-structured for your GitHub wiki.

Let me know which topic you'd like next! 🚀