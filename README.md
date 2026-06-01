## Dataset

The adjacency matrices for the 138 software systems were generated from open-source software projects collected from publicly available repositories. The source code of each project was analyzed using the commercial software analysis tool Understand (SciTools).

For every software system, Understand extracted dependency relationships among software artifacts such as classes, modules, functions, and files, and generated the corresponding binary dependency matrices. These matrices were subsequently used as input for our analysis pipeline, including software graph construction, rich-club coefficient computation, and structural analysis.

By relying on Understand, the extracted dependency information remains accurate, consistent, and representative of the actual structural interactions present within each software system.


### Dataset Access

Due to GitHub file size limitations, the dataset is hosted externally and can be downloaded from google drive:

https://drive.google.com/drive/folders/1e8leWZGRgf4_A6zoefgUsGZx-2Yx8W7Y?usp=sharing
