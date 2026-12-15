---
title: 'Basic LaTeX Document Components'
teaching: 10
exercises: 10
---

:::::::::::::::::::::::::::::::::::::: questions

- What is the basic structure of a LaTeX document?
- How do I see what my LaTeX document looks like when it's rendered?
- How can I change the appearance of text in my document?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Become familiar with the basic structure of a LaTeX document.
- Use TeXworks to render a LaTeX document into a PDF.
- Identify how to add special characters to a LaTeX document.
- Add bold and italic text formatting in the document.

::::::::::::::::::::::::::::::::::::::::::::::::

## Editing the Document
We can edit the `main.tex` file with TeXworks (or any text editor of your choice). Let's start by
creating a simple LaTeX document:

```latex
\documentclass{article}

\begin{document}
Hello World!

This is my first LaTeX document.
\end{document}
```

![Starting Document](fig/02-document-structure/document-getting-started.PNG){alt='A screenshot of the TeXStudio editor window with our current document.'}

::: callout

Errors happen! Check that you have entered each line in the text file exactly as written above.
Sometimes seemingly small input changes give large changes in the result, including causing a
document to not work. If you are stuck, try erasing the document and copying it fresh from the
lines above.

:::

## Looking at our document

Our first document shows us the basics. LaTeX documents are a mixture of text and commands.

- *Commands* start with a backslash `\` and sometimes have arguments in curly braces `{}`.
- *Text* is what you want to appear in the document and requires no special formatting.

Let's look at the commands we've used so far:

- `\documentclass{article}`: This command tells LaTeX what kind of document we are creating. (We
  might also use this command to instruct LaTeX to use a specific font size, paper size, or other
  document settings - more on this later!)
- `\begin{document}` and `\end{document}`: These commands mark the beginning and end of the
  document body. These commands are required in every LaTeX document and create the document body.

::: callout

You can have multiple `\begin{...}` and `\end{...}` pairs in a single LaTeX document, but
you must have exactly as many `\begin{...}` commands as `\end{...}` commands.

:::

Everything before the `\begin{document}` command is called the *preamble*. The preamble is where
you set up the document, including the document class, title, author, and any other settings you
want to apply to the entire document.

## Comments

We can add comments to our document by using the `%` character. Anything after the `%` on a line is
ignored by LaTeX. As in any other programming language, comments are useful for explaining what the
code is doing. We'll start incorporating comments into our document going forward to explain some
of the specifics of the LaTeX code we're writing.

As we go, you should use your version of the document to add your own comments as a way of taking
notes on what you're learning, and to act as a reference for yourself in the future!

```latex
% This command tells LaTeX what kind of document we are creating (article).
\documentclass{article}


% Everything before the \begin{document} command is called the preamble.
\begin{document} % The document body starts here
  Hello World!

  This is my first LaTeX document.
\end{document}
```

![Document with Comments](fig/02-document-structure/document-comments.PNG){alt='A screenshot of the TeXStudio editor window with our current document, now with commented out lines.'}

::: callout

Note that the comments are displayed in a different color in the text editor. This is called
"syntax highlighting". Not all text editors will do this by default, but you can often add syntax
highlighting to your text editor of choice.

:::

Going forward, the examples we provide will not always include comments, but you should add them
to your document as you see fit.

## Rendering the Document

As with our example from the previous episode, we can render our document by clicking on the
large green "Typeset" button in TeXworks, or by running the command `pdflatex main.tex` in
our terminal/console.

::: callout

When running the command in the terminal, make sure you have saved your document first, as the
command will only render the last saved version of the document.

:::

## Paragraphs

Note that we have an empty line between our two lines of text. This is important in LaTeX, as this
indicates a new paragraph. Let's try removing the empty line and recompiling the document to see
what happens.

You should see that the two lines of text are now displayed on the same line. This is because LaTeX
treats the two lines as part of the same paragraph. If you want to start a new paragraph, you need
to leave a blank line between the two paragraphs. Instead of using an empty line, there is also
the command `\par` that leads you to the same result of creating a new paragraph.
More on this in one of the challenges below.

## Special Characters

You've probably noticed by now that the characters `\`, `{`, and `}` are special characters in
LaTeX. There are others though, such as `$`, `%`, `&`, `#` and `^`. These characters tend to be
much less common in text, but you can use them by "escaping" them with a backslash. For example,

- `\%` produces `%`
- `\&` produces `&`
- `\#` produces `#`

and so on.

We can't simply add these special characters directly into our document, as LaTeX will interpret them as commands or have other special meanings.
Whenever we want to use them, we have to escape them with a backslash.

```latex
% This command tells LaTeX what kind of document we are creating (article).
\documentclass{article}


% Everything before the \begin{document} command is called the preamble.
\begin{document} % The document body starts here
  Hello World!

  This is my first LaTeX document.

  This document is 100\% complete.
\end{document}
```

::: spoiler

What about the `\` character itself?

The `\` character is used to escape other characters in latex, so it's not possible to escape it in the same way.
(In fact, `\\` is actually a specific command that has a particular purpose we'll see later!)
Instead, you can use `\textbackslash` to produce a backslash in your document.

:::


::: callout

Sometimes, special characters can, unintentionally, conflate with characters that are used after
that special character. You can prevent that by typing `{}` directly behind your special character.
The following LaTeX code gives you an example:

```latex
\documentclass{article}

\begin{document}

Without braces, LaTeX reads \textbackslash\^ a as one accent on a: \^ a.

To prevent that, type \^{} a. The braces tell LaTeX that the accent applies only to the character immediately following them.

\end{document}
```

:::

## Basic Text Formatting

We've introduced a few commands so far, like `\documentclass` `\begin` and `\end` but there are many more commands we can use!
They all have a similar kind of structure: a backslash followed by the command name, and sometimes followed by arguments enclosed in curly braces.

Let's start by modifying our document to include some basic text formatting commands.
The two commands we will use are `\textbf` for bold text and `\textit` for italic text.


```latex
% This command tells LaTeX what kind of document we are creating (article).
\documentclass{article}


% Everything before the \begin{document} command is called the preamble.
\begin{document} % The document body starts here
  \textbf{Hello World!}

  This is my first \textit{LaTeX document.}

  This document is 100\% complete.
\end{document}
```

We can combine these commands by nesting them one inside the other, to create text that is both bold and italic.

```latex
% This command tells LaTeX what kind of document we are creating (article).
\documentclass{article}


% Everything before the \begin{document} command is called the preamble.
\begin{document} % The document body starts here
  \textbf{Hello World!}

  This is my first \textit{LaTeX document.}

  This document is \textbf{\textit{100\% complete.}}
\end{document}
```

In this case, it doesn't matter in which order we nest the `\textbf` and `\textit` commands; the text will be both bold and italic.

## Challenges

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: What's wrong with this document?
<!--
[Application]
Found in: ## Looking at our document > - `\begin{document}`
-->

There is an error in the following LaTeX document. Can you find it?

(Feel free to make a new .tex file in a new project folder to test this out!)

```latex
\documentclass{article}

\title{My First LaTeX Document}

I've created a new LaTeX document.

But there's an issue with it that's preventing it from rendering correctly.

Can you find and fix the error?

\end{document}
```

:::::::::::::::::::::::: solution

## Answer

Each section of a LaTeX document must be enclosed in a pair of `\begin{...}` and `\end{...}`. This
document is missing the `\begin{document}` command.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: challenge

## Challenge: Displaying Special characters.
<!--
[Recall]
Found in: ## Special Characters
-->

How would I display the following text in a LaTeX document?

```
5 is greater than 3 & 2 is less than 4. This is 100% true.
```

:::::::::::::::::::::::: solution

## Answer

We need to use escapes before each of the special characters. The following LaTeX code will display
the text correctly:

```latex
5 is greater than 3 \& 2 is less than 4. This is 100\% true.
```

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: Text Formatting
<!--
[Extension]
Found in: ## Looking at our document > - *Commands* start with a backslash `\` + explanation of the task ("we use a command called underline")
Note: In markdown, *__underlined__* shows bold italic instead of underlined
-->

To make underlined text, we use a command called "underline".
Add the following sentence to your LaTeX document:

"This **sentence** contains text that is *italic* and *__underlined__*."

:::::::::::::::::::::::: solution

## Answer


```latex
This \textbf{sentence} contains text that is \textit{italic} and \underline{underlined}.
```

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: Paragraphs with `\par`.
<!--
[Application]
Found in: ## Paragraphs ("empty line" and "\par") + explanation of the task
-->

In the section about Paragraphs from above we learned that empty lines are important to create paragraphs.
However, there is also a LaTeX command called `\par` which might be of help for us.
Consider the LaTeX code below. Can you already guess which of these options prints *Hello World!* and *This is my first LaTeX document.* in two separate lines?
(Feel free to make a main.tex file in a new project folder to test this out!)

Option A:

```latex
Hello World!

This is my first LaTeX document.
```

Option B:

```latex
Hello World! This is my first LaTeX document.
```

Option C:

```latex
Hello World! \par This is my first LaTeX document.
```

Option D:

```latex
Hello World! \par

This is my first LaTeX document.
```

:::::::::::::::::::::::: solution

## Answer

The command `\par` initiates a new paragraph for us even if we write text in just one line (see Option C).
Option B is the only one out of all four options that does not create the intended new paragraph, as neither an empty line nor `\par` is used.

You might have expected Option D to add two blank lines, but interestingly it gives us the same result as Option A and Option C.
This is because `\par` just tells LaTeX "Start a new paragraph here".
Consecutive whitespace in a LaTeX document is always collapsed down to a line break, but since we already have one as a result of the `\par` command, LaTeX ignores this.

(There are ways to change the space between either specific lines or every line in a document. We will explore these later!)

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: keypoints

- We can use the commands `\textbf{}`, `\textit{}`, and `\underline{}` to format text as bold, italic, or underlined, respectively.
- The `%` character is used to add comments to a LaTeX document.
- LaTeX documents are a mixture of text and commands.
- Commands start with a backslash `\` and sometimes have arguments in curly braces `{}`.
- We can view errors by either clicking on the "Logs and output files" or hovering over the red
    circle in the text editor.

::::::::::::::::::::::::::::::::::::::::::::::::
