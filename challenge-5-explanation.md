Challenge 5 - HTML Repair Explanation

Introduction

The original HTML code container several structural, accessibility and semantic errors. I corrected these problems to make the document valid, accessible and properly structured using HTML5.

Problems Identified and Repairs Made

No. Original Problem Correction

1.  Missing DOCTYPE declation Added <!DOCTYPE html> to identify the document as HTML5. 2. Missing Language attribute Added lang="en" to the opening HTML element.
2.  Missing head element Added <head> to contain metadata and the page title.
3.  Missing character encoding Added <meta charset="UTF-8">.
4.  Missing viewport metadata Added viewport metadata for appropriate mobile display. 6. Missing page description Added a meta description
5.  Missing body element Added <body> to contain visible page content
6.  Incorrect heading hierarchy Changed <h3> to <h1> because it is the main page heading 9. Unclosed paragraph Added </p> to properly close the Welcome Paragraph
7.  Image missing alternative text Added an alt attribute describing the image
8.  Image missing dimensions Added width and height attributes
9.  Clickable div used as a button Replaced <div> with the native <button> element
10. Inline JavaScript event Removed onclick="submit()" because the task requires
    handler HTML-only markup
11. Missing semantic structure Added header, main and footer elements.
12. Missing closing structure Added the appropriate closing tags for the
    document elements

Corrected Code Summary

The repaired document now includes:

- HTML5 document declation.
- English Language declation.
- Character encoding and viewport metadata.
- A meaningful page title.
- Semantic header, main and footer elements.
- A properly structured heading.
- A correctly closed paragraph.
- A image with alternative text.
- A native keyboard-accessible button.

What I Learned

I learned how to identify common HTML errors and repair them using appropriate HTML5 elements. I also learned the importance of semantic structure, accessibility, correct heading hierarchy and meaningful alternative text.

Conclusion

The repaired HTML documents better structured and more accessible than the original. It is ready for checking with the W3C Nu HTML Checker.
