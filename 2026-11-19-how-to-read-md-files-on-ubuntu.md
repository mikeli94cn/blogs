You can read Markdown (.md) files on Ubuntu using built-in text editors, web browsers, dedicated desktop viewers, or terminal tools. Because Markdown is plain text, any basic editor can show the raw code, while specialised viewers render the headings, lists, and tables properly.

### 1. Terminal Viewers (Command Line)

If you are working in the terminal or over SSH, these tools format Markdown directly inside your console:

* **Glow.** This popular terminal reader renders headings, tables, and code blocks with colours and includes a built-in pager. Install it via Snap (sudo snap install glow) or Apt (sudo apt install glow), then run glow filename.md.
* **Bat.** An enhanced alternative to cat that adds syntax highlighting and line numbers. Install it with sudo apt install bat and run batcat filename.md.
* **Pandoc + Lynx.** Users on Stack Exchange note that you can convert Markdown to HTML on the fly and read it in a text-mode terminal browser. Run pandoc -s filename.md | lynx -stdin after installing both packages via apt.
* **Standard text commands.** You can always view the raw, unformatted text immediately without installing anything using cat filename.md or less filename.md.

### 2. Desktop Applications (GUI)

If you prefer a graphical window on your desktop, you have several options ranging from lightweight readers to full editors:

* **Okular.** KDE's document viewer renders Markdown files cleanly without editing clutter, as pointed out by a user on Ask Ubuntu. Install it with sudo apt install okular.
* **MDHero.** A lightweight, open-source Markdown viewer and editor available as a .deb package or AppImage from the MDHero website. It renders GitHub-Flavoured Markdown, math formulas, and diagrams.
* **VS Code or Mark Text.** Both editors offer split-screen or live-preview modes if you want to read and edit simultaneously. In VS Code, open any .md file and press Ctrl+Shift+V to open the rendered preview.
* **Ubuntu Text Editor (Gedit / GNOME Text Editor).** Double-clicking a .md file in Ubuntu's file manager opens it in the default text editor, which displays the raw Markdown text with basic syntax highlighting.

### 3. Web Browsers

You can render Markdown locally in Firefox, Chrome, or Chromium without installing heavy desktop software:

* **Browser extensions.** Install an extension like Markdown Viewer in Chrome or Firefox, then drag and drop your .md file into a browser tab to view it formatted.
* **Local web apps.** Tools like mdview.io let you open and render local .md files directly in your browser without uploading your data to a server.
* mdview CLI. Available on Snapcraft (sudo snap install mdview), this command-line utility launches a local .md file straight into your default web browser with automatic dark and light mode support.
