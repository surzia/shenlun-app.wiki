# Background

This wiki will document the components of an epub in epub format, and suggest possible ways to achieve epub generation.

The goals are:

* be able to make epub book from multiple source (local files/web)
* be able to update epub book

# Related

This section will display epub related information.

## What is epub?

EPUB is a widely used file format for digital books. It offers a reflowable layout, allowing content to adapt to different devices and reader preferences. EPUB supports interactive elements, multimedia, and customizable features. It is compatible with various devices and software applications, making it popular for e-book distribution.

## Epub components

An EPUB file consists of the following main components:

### Standardized ZIP Compression

An EPUB file is essentially a ZIP-compressed archive that contains all the digital book content and metadata.

### Open Container Format (OCF)

The root directory of an EPUB file contains an XML file called the Open Container Format (OCF) file. The OCF file defines the structure and metadata of the EPUB file.

### Open Packaging Format (OPF) file

The OPF file is the core metadata file of the EPUB, described in XML format. It includes information such as the book title, author, publication date, cover image, and chapter structure.

### XHTML or HTML Content

EPUB files use XHTML or HTML to present the actual content of the book. These files form the chapters and pages of the ebook and can include text, images, links, and other multimedia elements.

### CSS Stylesheets

To control the appearance and layout of the ebook, EPUB files use CSS (Cascading Style Sheets). CSS stylesheets define properties such as font, color, spacing, and other style attributes for the text.

### Related Resource Files

EPUB files may contain additional files and folders, such as images, fonts, stylesheets, scripts, or other media resources. These resource files are related to the content and design of the EPUB.

# Apporach

The user interface will be:

- Initialize a epub book, make files and folders from template
- Fullfill book content, create related xhtlm files
- Publish editon, zip to epub
