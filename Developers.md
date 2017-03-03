# WillNotebook's Architecture

main.py - The Python server that does all the interpretation of the input cells. It's responsible for creating, saving, loading and interpreting the input cells.

engine.py - The WillNotebook's engine is responsible for the page functionality. It's there where you include new shortcuts, properly render the cells, and all the dynamic stuff as automatic numbering.

notebook.html - This is the Willnotebook's layout and appearance file. In conjunction with the stylesheets, it's responsible for the document appearance and menus, document and sidebars layout.

*Exporter.py - Those are exporter classes used to convert .will files to different formats, like .pdf, .tex and .docx.

# Submodules

Willnotebook uses some external modules to work. For now, Mathjax and Brython are the only submodules included in the repository (they are actually hard copied right now, but I'll fix that later).

# Python Libraries

There are several libraries used in the WillNotebook. Here are some and why they are used:

- CherryPy - Used as the server that serves the WillNotebook's page and does all the backend stuff;
- Python-docx - Used for exporting .will files into .docx files;
- Browser - Included in the Brython project, it is used for dynamically creating the document in the page and calling some javascript code;
- Random - Used for generating section IDs for running several documents at the same time;
- OS - Used to call external software, like using LaTeX for creating the citations and references;
- Dill - It's used to save the code state. For example, you won't need to rerun your python code cells to use the variables and results after opening a document;
- Sympy - It's used to generate LaTeX output and solve the equations in the document.

