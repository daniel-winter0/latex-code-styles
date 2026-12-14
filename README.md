
# LaTeX Programming Code Styles

A collection of reusable LaTeX styles for displaying source code from different programming languages with syntax highlighting and monospace fonts.

## Overview

This collection uses the LaTeX `listings` and `xcolor` packages to provide consistent, reusable code formatting.

### Features

- Syntax highlighting
- Monospace font formatting
- Customisable colour schemes
- Line numbering
- Automatic line wrapping
- Code borders and backgrounds
- Loading code from external source files
- Writing code directly inside LaTeX documents
- Support for multiple programming languages

---

## 1. Example Directory Structure

```text
latex-code-styles/
│
├── README.md
├── common.tex
│
├── pythonstyle.tex
├── javastyle.tex
├── cppstyle.tex
├── javascriptstyle.tex
├── htmlstyle.tex
├── cssstyle.tex
├── sqlstyle.tex
│
└── examples/
    ├── example.py
    ├── example.java
    ├── example.cpp
    ├── example.js
    ├── example.html
    ├── example.css
    └── example.sql
```

---

## 2. Required Packages

The `common.tex` file imports the required packages:

```latex
\usepackage{xcolor}
\usepackage{listings}
```

These provide:

- `xcolor`: Colour definitions and coloured text.
- `listings`: Source code formatting and syntax highlighting.

**Important:** These packages are already imported through `common.tex`. You do not need to import them separately in your main document.

Any colours, commands or environments provided by these packages are also available throughout your main document.

For example:

```latex
\textcolor{red}{Red text}

\definecolor{myblue}{RGB}{30,80,180}

\textcolor{myblue}{Custom blue text}
```

---

## 3. Importing Styles

Import the shared configuration and desired language styles in your main document preamble, before `\begin{document}`.

Example:

```latex
% Import shared configuration
\input{latex-code-styles/common.tex}

% Import language styles
\input{latex-code-styles/pythonstyle.tex}
\input{latex-code-styles/cppstyle.tex}
\input{latex-code-styles/javastyle.tex}
```

You only need to import the language styles that you intend to use.

**Import `common.tex` exactly once**, before importing any language styles.

---

## 4. Displaying Code from an External File

Each language style defines its own command for loading external source code files.

| Language | Command |
|---|---|
| Python | `\pythoncode{}` |
| Java | `\javacode{}` |
| C++ | `\cppcode{}` |
| JavaScript | `\javascriptcode{}` |
| HTML | `\htmlcode{}` |
| CSS | `\csscode{}` |
| SQL | `\sqlcode{}` |

### Examples

Python:

```latex
\pythoncode{examples/example.py}
```

Java:

```latex
\javacode{examples/example.java}
```

C++:

```latex
\cppcode{examples/example.cpp}
```

JavaScript:

```latex
\javascriptcode{examples/example.js}
```

HTML:

```latex
\htmlcode{examples/example.html}
```

CSS:

```latex
\csscode{examples/example.css}
```

SQL:

```latex
\sqlcode{examples/example.sql}
```

These commands automatically load the specified file and apply the appropriate syntax highlighting.

Relative paths can be used to access files in other directories.

---

## 5. Displaying Code Directly

Code can also be written directly inside your LaTeX document without creating an external file.

Use the `lstlisting` environment:

```latex
\begin{lstlisting}[style=pythonstyle]
def hello():
    message = "Hello, world!"
    print(message)
\end{lstlisting}
```

Replace `pythonstyle` with the appropriate style name.

| Language | Style name |
|---|---|
| Python | `pythonstyle` |
| Java | `javastyle` |
| C++ | `cppstyle` |
| JavaScript | `javascriptstyle` |
| HTML | `htmlstyle` |
| CSS | `cssstyle` |
| SQL | `sqlstyle` |

---

## 6. Customising Formatting

Each language style file contains its own formatting and colour configuration.

Common `listings` options include:

| Option | Purpose |
|---|---|
| `basicstyle` | Controls font and font size |
| `keywordstyle` | Controls keyword colours |
| `stringstyle` | Controls string colours |
| `commentstyle` | Controls comment colours |
| `numbers` | Enables or disables line numbering |
| `backgroundcolor` | Changes the code background |
| `breaklines` | Enables automatic line wrapping |
| `frame` | Adds a border around code |
| `tabsize` | Controls indentation width |

### Examples

Small monospace font:

```latex
basicstyle=\ttfamily\small
```

Disable line numbers:

```latex
numbers=none
```

Set a white background:

```latex
backgroundcolor=\color{white}
```

Change keyword colours:

```latex
keywordstyle=\color{blue}\bfseries
```

These settings can be modified inside the individual language style files.

---

## 7. Shared Configuration

The `common.tex` file is responsible for shared configuration.

It contains:

- Required package imports.
- Shared colour definitions.
- Default code formatting.
- Default line numbering.
- Default background and border colours.
- General `listings` configuration.

Individual language files contain:

- Language-specific colour definitions.
- Syntax highlighting configuration.
- Unique `listings` style names.
- Commands for loading external source files.

This avoids duplicating package imports and shared configuration across every language.

### Why use a shared configuration?

If you want to change the default code font, background or border, you can modify `common.tex` instead of editing every individual language file.

---

## 8. Naming Conventions

Use consistent naming conventions across all language style files.

| Language | File | Style | Command |
|---|---|---|---|
| Python | `pythonstyle.tex` | `pythonstyle` | `\pythoncode{}` |
| Java | `javastyle.tex` | `javastyle` | `\javacode{}` |
| C++ | `cppstyle.tex` | `cppstyle` | `\cppcode{}` |
| JavaScript | `javascriptstyle.tex` | `javascriptstyle` | `\javascriptcode{}` |
| HTML | `htmlstyle.tex` | `htmlstyle` | `\htmlcode{}` |
| CSS | `cssstyle.tex` | `cssstyle` | `\csscode{}` |
| SQL | `sqlstyle.tex` | `sqlstyle` | `\sqlcode{}` |

When adding new languages, follow the same naming convention.

Use unique colour names, style names and commands to avoid conflicts.

---

## 9. Complete Example Document

The following example demonstrates how to import the shared configuration, import multiple languages and display external source files.

```latex
\documentclass{article}

\usepackage[margin=2cm]{geometry}

% Shared configuration
\input{latex-code-styles/common.tex}

% Language styles
\input{latex-code-styles/pythonstyle.tex}
\input{latex-code-styles/cppstyle.tex}
\input{latex-code-styles/javastyle.tex}
\input{latex-code-styles/javascriptstyle.tex}
\input{latex-code-styles/htmlstyle.tex}
\input{latex-code-styles/cssstyle.tex}
\input{latex-code-styles/sqlstyle.tex}

\begin{document}

\section{Python}
\pythoncode{latex-code-styles/examples/example.py}

\section{Java}
\javacode{latex-code-styles/examples/example.java}

\section{C++}
\cppcode{latex-code-styles/examples/example.cpp}

\section{JavaScript}
\javascriptcode{latex-code-styles/examples/example.js}

\section{HTML}
\htmlcode{latex-code-styles/examples/example.html}

\section{CSS}
\csscode{latex-code-styles/examples/example.css}

\section{SQL}
\sqlcode{latex-code-styles/examples/example.sql}

\end{document}
```

---

## 10. Important Notes

1. Always import `common.tex` before importing language styles.
2. Import `common.tex` only once per document.
3. Do not import `xcolor` or `listings` repeatedly in individual language files.
4. Source code files must exist at their specified paths.
5. File extensions do not automatically determine syntax highlighting.
6. The selected command or `lstlisting` style determines the formatting.
7. Use unique colour names, style names and commands to avoid conflicts.
8. The `listings` package works with pdfLaTeX, XeLaTeX and LuaLaTeX.
9. Syntax highlighting is rule-based, so some advanced language features may not be highlighted perfectly.
10. The HTML, CSS and JavaScript definitions use custom language configurations.

---

## 11. Adding More Languages

To add another programming language:

1. Create a new `.tex` file for the language.
2. Define unique colours for keywords, strings and comments.
3. Define a language configuration if one is not already available in `listings`.
4. Create a unique `\lstdefinestyle`.
5. Create a custom command using `\lstinputlisting`.
6. Import the new style file in your main document.
7. Add the language to this README.

Example command definition:

```latex
\newcommand{\examplecode}[1]{%
    \lstinputlisting[style=examplestyle]{#1}%
}
```

---

**End of Documentation**
