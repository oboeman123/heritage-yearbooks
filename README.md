# Heritage High School yearbooks

A website for reading and searching 52 yearbooks from Monroeville and Hoagland, Indiana:

- Heritage High School, *Lantern*, 1969 to 1988
- Hoagland High School, *Ship's Log*, 1939, 1947 and 1952 to 1968
- Monroeville High School, *Echo*, *The Cub* and *The Viking*, 1911 to 1968 (10 books)
- Heritage Junior High, *Just Once More*, 1980 to 1982

The scans come from the Internet Archive. The Allen County Public Library Genealogy Center supplied all of them except the 1971 *Lantern*, which is a Classmates.com scan.

## Hosting

This is a plain website with no build step. In the repository's Settings, open Pages, choose "Deploy from a branch", pick `main` and `/ (root)`, and save.

## Files

- `index.html`: the whole site
- `books.json`: page counts, sizes and page numbers for each book
- `c/`: covers
- `p/` and `a/`: page images, several pages to a file
- `t/` and `w/`: the text of each page and where each word sits, for search
