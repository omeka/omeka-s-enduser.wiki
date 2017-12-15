## Writing documentation

Documentation should be written in (Github-flavored) [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet). 

New page files should be saved in the appropriate folder, corresponding to the structure of the left-hand navigation on the Omeka S Admin dashboard. Pages which do not relate to a subset of the left-hand navigation should go in the main level of the documentation directory.

### Formatting
Section headings should start with H2 (`##`).

**Links**  
Links should be composed as relative to the current file. 

**Images**  
Images for a file go into the files director of the directory in which the file sits (so, for content files, images go into the `contentimages` directory). 

## Updating the documentation
Commit changes to the master branch of this repository. If you have significant changes (structural overhauls, unreleased modules or functionality), create a branch in which to work until those changes are ready for publication.

Once you have committed your changes to this repository, alert one of the developers so that they can push the changes to the site.

### Adding a new page to the navigation
Navigation is managed through the `mkdocs.yml` file. 