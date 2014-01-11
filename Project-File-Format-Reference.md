This document describes the appleseed project file format. It is written to be easy to read and understand, but it also contains enough details to be considered as a reference document.

The appleseed project file format is not cast in stone. Although it is fairly stable, new releases of appleseed often bring small changes to the file format such as new entity models, new parameters or new attributes. Therefore the only version of appleseed that is guaranteed to match this specification exactly is the one stated at the top of this document.

In order to improve the quality of this document, please report errors, typos, omissions as well as incomplete or unclear material.

### Table of Contents

* [1. Introduction](#introduction)
* [2. Conventions](#conventions)
* [3. Concepts](#conventions)
* [4. File Structure](#file-structure)

<a name="introduction"/>
### 1. Introduction

The appleseed project file format is based on the XML standard. XML is a textual format with a strict, well-defined syntax and a large ecosystem of authoring tools and parsers.

The choice of XML was motivated as follow:
* As a textual format, it is easy to read, modify, author, diff and merge.
* It has a strict, well-defined syntax.
* With XML Schema, it is possible to define a strict grammar and enforce it at runtime.
* It has a rich ecosystem of authoring tools and parsers.

A quick XML recap:
* The order of attributes is irrelevant.
* Comments take the following form:

        <!-- a comment -->

* Comments can spawn several lines.
* All XML elements need closing tags.
* An empty element (an element without text or child element) can be closed as follow:

        <parameter name=”x” value=”42” />

  This is equivalent to:

        <parameter name=”x” value=”42”></parameter>

Traditionally, appleseed project files use the `.appleseed` extension.

<a name="conventions"/>
### 2. Conventions

<a name="concepts"/>
### 3. Concepts

<a name="file-structure"/>
### 4. File Structure

<a name="annexes"/>
### 5. Annexes
