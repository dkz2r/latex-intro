---
title: Setup
---

## Software Setup

This workshop will be demonstrated using [TeXStudio](https://www.texstudio.org/) to write and
render LaTeX documents. TeXStudio is a feature-rich, integrated LaTeX writing environment with
syntax highlighting, an integrated PDF viewer, and inline error checking. It is available for
Windows, macOS, and Linux.

Because TeXStudio is an **editor**, it needs a separate LaTeX **distribution** to compile documents.
The distribution provides the compilers and various packages which we will use throughout this
workshop.

::: caution

The distribution is quite large and can take quite a while to install! Please make sure to do this
ahead of the workshop!

:::

::: callout

It is not a requirement that you use TeXStudio - if you have an alternative IDE you would prefer,
that is perfectly fine!

:::

## Step 1: The Editor

We will be using TeXStudio for our demonstration.
Directions for this may vary based on your operating system.

::: tab

::: tab

1. [Download TeXStudio](https://texstudio.org/#download). Select the version appropriate for your
     operation system. You can use either the installer or the portable version - both will work
     similarly.
2. When you open the program, you should see a message warning that "No LaTeX Distribution can be found." That's ok! That's the next step.


Run the installer. When the dialog appears, select "Install" and click "Next".

!!!

When the installation is complete, you can close the installer windows.

!!!

:::

## Step 2: The Distribution

1. [Download the Distribution from TexLive](https://tug.org/texlive/windows.html).
2. Run the installer. Ensure you have enough disk space to install all of the packages (The entire
     distribution is quite large - around 11GB). *It will take several hours to complete, so ensure that you do this well before the workshop*

![The TexLive Installer](./fig/TexLive-Installer.png){alt='The TexLive installer.'}

![Installing the Distribution](./fig/TexLive-Installer-installing.png){alt='A Screenshot of the distribution being installed.'}

## Verify Installation

Open TeXStudio. You should see the main editor window with an empty document area.

Create a new file by selecting "File" > "New" (or pressing `Ctrl+N`) and paste the following
code into the editor. This document loads all of the packages used throughout the workshop, so
compiling it successfully confirms that your installation is complete.

```latex
\documentclass{article}
\usepackage{amsmath}                     % mathematics formatting
\usepackage{array}                       % extended table column types
\usepackage[ngerman,english]{babel}      % multilingual support
\usepackage[style=authoryear]{biblatex}  % bibliography management
\usepackage{booktabs}                    % professional table rules
\usepackage[autostyle]{csquotes}         % context-sensitive quotation
\usepackage{enumitem}                    % customisable lists
\usepackage[margin=1in]{geometry}        % page layout
\usepackage{graphicx}                    % including graphics
\usepackage{hyperref}                    % hyperlinks and cross-references
\usepackage{lipsum}                      % placeholder text
\usepackage{multirow}                    % multi-row table cells
\usepackage[parfill]{parskip}            % paragraph spacing
\usepackage{siunitx}                     % scientific units
\usepackage{tgtermes}                    % TeX Gyre Termes font
\usepackage{wrapfig}                     % text-wrapped figures
\usepackage[table]{xcolor}               % colour support

\begin{document}
Hello, \LaTeX!
\end{document}
```

Press **F5** (or select "Tools" > "Build & View") to compile the document. TeXStudio will run
the LaTeX compiler and, if successful, display the resulting PDF in the panel to the right of the
editor.

![](){alt="The TeXStudio editor with the Hello LaTeX code on the left and the compiled PDF showing 'Hello, LaTeX!' on the right"}

If you see the text "Hello, LaTeX!" in the PDF panel, your installation is working correctly.

### Troubleshooting

If you encounter an error during compilation like
"texstudio_iubQaA.tex: error: 6: File `biblatex.sty' not found. \usepackage`", this indicates that
you are missing some of the required LaTeX packages and will need to install them in your
distribution. This will depend on the distribution you chose earlier.

![](./fig/mik_tex_download_page.png){alt="The MiKTeX download page showing the Windows installer option"}

Run the installer and follow the prompts. Installing for all users (rather than just the current
user) is recommended if you have administrator rights on your machine. Keep the remaining default
options.

When the installation is complete, you can close the installer.

:::

### Step 2 — Install TeXStudio

Visit the TeXStudio website (!!!  link to the TeXStudio download page) to download the latest
installer for Windows. For most machines, download the 64-bit Windows installer (`x86_64`).

![](./fig/tex_studio_download_page.png){alt="The TeXStudio download page showing the Windows installer options"}

Run the downloaded `.exe` file. Click "Next" through the prompts, then click "Install". When the
installation is complete, click "Finish".

![](./fig/tex_studio_progress.png){alt="The TeXStudio installer on Windows showing the installation progress"}

## macOS Installation

macOS users need to install two pieces of software: MacTeX (the LaTeX distribution) and
TeXStudio.

### Step 1 — Install MacTeX

Visit the MacTeX [download page](https://tug.org/mactex/mactex-download.html) and
download the "MacTeX.pkg" file.

![](){alt="The MacTeX download page showing the MacTeX.pkg download link"}

Double-click the downloaded "MacTeX.pkg" file to start the installation process. Follow the
prompts to complete the installation. The default installation options are recommended for most
users.

![](){alt="The MacTeX installer on macOS showing the default installation options"}

### Step 2 — Install TeXStudioa

Visit the TeXStudio [download page](https://texstudio.org/#download) and download the
macOS version. Two builds are available: one for Intel Macs and one for Apple Silicon (M1/M2/M3)
Macs. Download the version that matches your hardware.

![](){alt="The TeXStudio download page showing the macOS zip file options for Intel and Apple Silicon"}

Unzip the downloaded file and drag the TeXStudio application into your "Applications" folder.

**Note:** Because TeXStudio is distributed without an Apple Developer signature, macOS may
display a warning that it cannot verify the developer. If this happens, do not double-click the
icon. Instead, hold **Control**, click the TeXStudio icon, and select "Open" from the
context menu. A dialog will appear asking you to confirm that you want to open the application;
click "Open".

![](){alt="The macOS security dialog warning about an unidentified developer, with the Open button highlighted"}

## Unix/Linux Installation

Linux users need to install two pieces of software: TeX Live (the LaTeX distribution) and
TeXStudio.

### Step 1 — Install TeX Live

Install TeX Live using your distribution's package manager. The `texlive-full` package is
recommended for this workshop, as it includes all of the packages used in the exercises.

**Debian/Ubuntu:**

```bash
sudo apt update
sudo apt install texlive-full
```

**Fedora/RHEL:**

```bash
sudo dnf install texlive-scheme-full
```

Note that the full TeX Live installation is large and the download may take some time.

### Step 2 — Install TeXStudio

::: tab

### Package Manager (Recommended)

TeXStudio is available in the package repositories for most major Linux distributions. Install it
using your package manager:

```bash
sudo apt install texstudio
```

### AppImage

NOTE: Need someone to verify these instructions.

If you prefer not to use your package manager, a self-contained AppImage is available from the
TeXStudio GitHub releases page.

Download the file ending in `-x86_64.AppImage`. Then open a terminal in the directory where you
saved it and run:

```bash
chmod +x texstudio-*-x86_64.AppImage
./texstudio-*-x86_64.AppImage
```

:::

## Configure the Default Compiler

TeXStudio defaults to pdfLaTeX as its compiler. This workshop uses **LuaLaTeX**, which supports
modern font handling (including the `fontspec` package) and is required for some exercises. You
should change the default compiler before you begin.

Open TeXStudio and go to **Options** > **Configure TeXstudio…** (on macOS: **TeXstudio** >
**Preferences…**).

![](./fig/tex_studio_config.png){alt="The TeXStudio menu bar with Options highlighted and Configure TeXstudio selected from the drop-down"}

In the configuration dialog, select **Build** from the left-hand panel. Under **Default Compiler**,
open the drop-down menu and select **LuaLaTeX**.

![](./fig/tex_live_set_compiler.png){alt="The TeXStudio Build configuration panel showing the Default Compiler drop-down set to LuaLaTeX"}

Click **OK** to save the change.

## Verify Installation

Open TeXStudio. You should see the main editor window with an empty document area.

![](){alt="The TeXStudio main window showing the editor panel, structure panel on the left, and messages panel at the bottom"}

Create a new file by selecting "File" > "New" (or pressing `Ctrl+N`) and paste the following
code into the editor. This document loads all of the packages used throughout the workshop, so
compiling it successfully confirms that your installation is complete.

```latex
\documentclass{article}
\usepackage{amsmath}                     % mathematics formatting
\usepackage{array}                       % extended table column types
\usepackage[ngerman,english]{babel}      % multilingual support
\usepackage[style=authoryear]{biblatex}  % bibliography management
\usepackage{booktabs}                    % professional table rules
\usepackage[autostyle]{csquotes}         % context-sensitive quotation
\usepackage{enumitem}                    % customisable lists
\usepackage[margin=1in]{geometry}        % page layout
\usepackage{graphicx}                    % including graphics
\usepackage{hyperref}                    % hyperlinks and cross-references
\usepackage{lipsum}                      % placeholder text
\usepackage{multirow}                    % multi-row table cells
\usepackage[parfill]{parskip}            % paragraph spacing
\usepackage{siunitx}                     % scientific units
\usepackage{tgtermes}                    % TeX Gyre Termes font
\usepackage{wrapfig}                     % text-wrapped figures
\usepackage[table]{xcolor}               % colour support

\begin{document}
Hello, \LaTeX!
\end{document}
```

Press **F5** (or select "Tools" > "Build & View") to compile the document. TeXStudio will run
the LaTeX compiler and, if successful, display the resulting PDF in the panel to the right of the
editor.

![](){alt="The TeXStudio editor with the Hello LaTeX code on the left and the compiled PDF showing 'Hello, LaTeX!' on the right"}

If you see the text "Hello, LaTeX!" in the PDF panel, your installation is working correctly.

### Troubleshooting

If you encounter an error during compilation like
"texstudio_iubQaA.tex: error: 6: File `biblatex.sty' not found. \usepackage`", this indicates that
you are missing some of the required LaTeX packages and will need to install them in your
distribution. This will depend on the distribution you chose earlier.

::: tab

### TeX Live

If you installed TeX Live using the full installation option, you should have all of the
required packages. If you chose a custom installation, you may need to install additional packages
using the TeX Live Manager. Open the TeX Live Manager application and search for the missing
package (for example, "biblatex"). Select the package from the search results and click "Install"
to add it to your distribution.

You may also install missing packages using the command line. Open a terminal and run the following
command, replacing `<package-name>` with the name of the missing package:

```bash
tlmgr install <package-name>
```

### MiKTeX

TODO: Add instructions for installing missing packages in MiKTeX.

:::

## Backup Option: Overleaf

If you are unable to install software on your device (for example, because it is a
managed or corporate machine), you can use **Overleaf** as a browser-based alternative.
Overleaf is a free, online LaTeX editor — no installation is required, and it works in any
modern web browser.

::::::::::::::::::::::::::::::::::::::::: callout

### Using Overleaf Instead of a Local Installation

Please note that local installation of TeXStudio is strongly preferred for this workshop, as some
exercises may rely on features or file access that are not available in the browser-based
environment. Use Overleaf only if you cannot install software on your machine.

::::::::::::::::::::::::::::::::::::::::::::::::
