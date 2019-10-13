Welcome to the PDR wiki! This wiki will contain information to get you started with LaTeX and Git, so you can get started in no time.

# Getting started

Follow the steps below, and you'll find yourself ready to write the PDR:

## Getting access to the GitHub organization
0. Make a GitHub account (use your real name as your display name).
1. Add your username/email address to the [Google Docs spreadsheet](https://drive.google.com/open?id=1C1PMHB6CbiF5UQsX8oR6Dqz43f49qTs1cYNDjz7R1hw).
2. Accept your invitation to the organization (you receive an email invitation once you have been added by an admin).
## Getting `git` on your PC
3. Install the [GitHub Desktop client](https://desktop.github.com/) on your PC.
4. Login with your GitHub account.
5. Clone this repository to your PC by copying the following link to the GitHub Desktop client: `https://github.com/UIUC-ISS-Student-Launch-19-20/PDR.git`
## Getting LaTeX on your PC
6. Install the [TeXLive distribution](https://www.tug.org/texlive/acquire-netinstall.html) on your PC.

    1. Install either the light version (~1.5 GB) or the recommended version (~3.3 GB).
    2. Test if your installation has worked by navigating to the `PDR.tex` file you just cloned.
    3. Open this file in TeXStudio and press <kbd>F5</kbd>
    4. Your file should have successfully compiled, and you should see the result in the right panel.
    5. (*macOS only*) At the end of your installation, TeXLive will ask you to add a folder to your `path` variable. Check [this tutorial](https://www.architectryan.com/2012/10/02/add-to-the-path-on-mac-os-x-mountain-lion/) on how to add this directory.

7. (*optional*) Install [Visual Studio Code](https://code.visualstudio.com/) (VS Code) on your PC.
    1. Download the [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) extension.
    2. Navigate to your cloned PDR folder, and open `PDR.tex` in VS Code.
    3. Split the editor window by pressing <kbd>⊞ Windows</kbd>+<kbd>/</kbd> (or <kbd>⌘ Command</kbd>+<kbd>/</kbd>), and drag the PDR.pdf document to the right pane.
    4. Press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>B</kbd> (<kbd>⌘ Command</kbd>+<kbd>⌥ Alt</kbd>+<kbd>B</kbd> on macOS) to build the document.
    5. You should see your document appear in its updated form.

## Pushing changes

8. In your GitHub Desktop client or VS Code, be sure to switch to the `development` branch.
9. Add your files and make any changes.
10. Commit your changes and add a commit message. Refer to [@roberpainsi's write up](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53) for guidelines on proper commit messages.
11. Once your changes have been committed, and you feel like it's worth to merge the `development` branch with the `master` branch, go ahead and file a pull request.

# Using LaTeX

LaTeX may seem daunting at first, but it's easy to get a hang of it. This wiki will be expanded to showcase features and address common questions. In the meantime, check out Rick Freedman's [*A Super Brief, Yet Super Awesome, LaTeX Cheat Sheet*](https://people.cs.umass.edu/~freedman/resources/Freedman_LaTeXCheatSheet.pdf).