# Cutie XML Parser

Cutie XML Parser is a lightweight and simple C library for parsing, traversing, and manipulating XML files. It is designed to be easy to integrate and use in C projects.

## Features

- **Load XML**: Parse XML files into a DOM-like structure.
- **Traverse**: Navigate through nodes, access children by index or tag name.
- **Attributes**: Read and modify XML attributes.
- **Write XML**: Save the modified XML structure back to a file with indentation support.
- **Memory Management**: Helper functions to free allocated memory.

## Getting Started

### Prerequisites

- A C compiler (GCC, Clang, MSVC, etc.)

### Installation

Simply copy the `cutie_xml.h` file into your project directory and include it in your source file.

```c
#include "cutie_xml.h"
```

### Compilation

To compile the project, you can use `gcc`:

```bash
gcc main.c -o main
```

### Running

Run the executable:

```bash
./main
```

## API Overview

### Structures

- `XMLDocument`: Represents the entire XML document.
- `XMLNode`: Represents a single XML tag/node.
- `XMLAttribute`: Key-value pair for node attributes.
- `XMLNodeList`: A list of XML nodes.

### Key Functions

- `int XMLDocument_load(XMLDocument *doc, const char *path)`: Loads an XML file.
- `int XMLDocument_write(XMLDocument *doc, const char *path, int indent)`: Writes the XML to a file.
- `void XMLDocument_free(XMLDocument *doc)`: Frees memory used by the document.
- `XMLNode *XMLNode_child(XMLNode *parent, int index)`: Gets a child node by index.
- `XMLNodeList *XMLNode_children(XMLNode *parent, const char *tag)`: Gets all children with a specific tag.
- `XMLAttribute *XMLNode_attr(XMLNode *node, char *key)`: Gets an attribute by key.

### To learn more

visit : [xml_parsers](https://www.hurix.com/blogs/understanding-the-importance-of-parsers-in-xml/)