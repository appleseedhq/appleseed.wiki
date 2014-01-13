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

#### 2.1. Coordinate System

appleseed uses a right-handed coordinate system, where X+ (positive X axis) points to the right, Y+ points upward and Z+ points out of the screen, toward the viewer.

#### 2.2. Units

appleseed is not tied to the use of particular units (e.g. for distance). Any unit (like meters or inches) may be used as long as it is used consistently for the whole scene and all other measures (e.g. radiance) are scaled appropriately.

#### 2.3. Identifiers

Identifiers, such as entity names, are user-defined strings assigned to entities in order to uniquely identify them within a scene and allow entities to reference each other.

Identifiers can use any characters that is allowed by the XML standard, including spaces. Identifiers are case-sensitive: “bunny” and “Bunny” are considered distinct identifiers.

#### 2.4. Scopes

A scope is a context in which an entity can be defined and used. The scene defines a scope, and each assembly defines its own distinct scope.

When an entity A references another entity B, the referenced entity B is first searched in the same scope as entity A, then in the immediately parent scope, then in the next parent scope, etc.

For instance, if a BSDF located in an assembly references a color (by name), a color with this name will be first searched in the scope of the assembly containing the BSDF. If a color with this name is found in this scope, it will be bound to the BSDF. Otherwise, it will be searched in the parent scope, in this case the scope of the scene. If one is found there, it will be bound to the BSDF, otherwise an error will be emitted and rendering will stop since there is no other scope to look for the color.

<a name="concepts"/>
### 3. Concepts

#### 3.1. Assemblies

An assembly is a part of a scene. It can either be fully self-contained, or it can reference elements from the parent scene, but in no circumstances can an assembly reference elements from another assembly.

Assemblies can be loaded on-demand by the renderer (lazy loading). They can also be unloaded (“flushed”) during rendering to free some memory. Finally, an assembly can be rotated, translated or scaled during rendering, at virtually no cost (but rendering will be started again from scratch).

Assemblies can also be instantiated multiple times: that is, an assembly can be replicated many times in the scene with a minimal impact on memory usage.
Assemblies are a relatively heavyweight primitive and should be used sparsely (TODO: measure the real cost of assemblies).

#### 3.2. Objects

An object is a geometric entity: it defines a shape and assigns materials to it.

All objects of an assembly are loaded when the assembly is loaded. Individual objects cannot be unloaded. Objects can be instantiated but there is no memory advantage in doing so (objects’ geometry is replicated).

#### 3.3. Instances

appleseed distinguishes entities and entity instances. For instance, objects, assemblies and textures are entities. They cannot be used or referenced directly: they must be instantiated first. Instantiating an entity usually means placing it in the scene (defining its position, orientation and scale) and often allows setting additional parameters on the instance.

The sections 4.2.1 (assembly instances), 4.2.1.7 (object instances) and 4.2.8 (texture instances) detail which additional parameters can be set on those particular instance types.

#### 3.4. The Material Model

In appleseed, the appearance of objects is defined by materials. A material is a collection of entities defining its light reflection, light emission and shading properties.

The principal characteristic of a material is its appearance when lit by an exterior light source, that is how it reflects (for opaque materials) or transmits (for transparent materials) the incoming light. In appleseed, the reflection/transmission properties of a material are defined by [Bidirectional Scattering Distribution Functions](http://en.wikipedia.org/wiki/Bidirectional_scattering_distribution_function) (BSDF). A BSDF characterizes how much of the light energy coming from a given direction is reflected/transmitted in another given direction.

BSDF fall into two broad categories:
* BRDF (for Bidirectional Reflection Distribution Functions) define how light is reflected by the surface of opaque materials.
* BTDF (for Bidirectional Transmission Distribution Functions) define how light is transmitted through the surface of transparent or translucent materials.

In appleseed, a material may also emit light. The light emission properties of a material are defined by Emission Distribution Functions (EDF). An EDF characterizes the amount of light energy (intensity and “color”) emitted in a given direction

If a material has no EDF associated, it doesn’t emit light.

Finally, an appleseed material must define a surface shader which will describe how directly visible surfaces (surfaces that are directly visible to the camera) are rendered. For physically-based rendering, a “physical” surface shader must be used: it simply uses the EDF and BSDF of the material to determine the appearance of directly visible surfaces.

<a name="file-structure"/>
### 4. File Structure

#### 4.1. General File Structure

A valid project file should start with a XML declaration specifying the version of XML being used and the encoding of the file, [although this is not strictly required by the XML recommendation](http://www.w3.org/TR/REC-xml/#sec-prolog-dtd):

    <?xml version="1.0" encoding="UTF-8"?>

The file should then contain the root element <project>:

    <project>
    ...
    </project>

The <project> element must contain exactly three elements, in this order:
1. A <scene> element containing the description of the scene contents
2. An <output> element containing the description of the desired outputs
3. A <configurations> element containing the rendering parameters.

A valid project file thus always adhere to the following structure:

    <?xml version="1.0" encoding="UTF-8"?>
    <project>
        <scene>
            <!-- Description of the scene contents goes here -->
        </scene>
        <output>
            <!-- Description of the desired outputs goes here -->
        </output>
        <configurations>
            <!-- Rendering parameters organized in configurations go here -->
        </configurations>
    </project>

#### 4.x. The `<assembly>` Element

###### Description

The `<assembly>` element defines a new assembly. Inside the `<assembly>` element, the order of the child elements is irrelevant.

###### Presence

There may be zero, one or many `<assembly>` elements inside a `<scene>` or `<assembly>` element.

###### Attributes

| Attribute               | Description                                         |
| :---------------------- | :-------------------------------------------------- |
| `name`                  | *Required attribute.* The name of the assembly.     |

###### Child Elements

| Element                 | Description                                         |
| :---------------------- | :-------------------------------------------------- |
| `bsdf`                  | Add a new BSDF to the assembly.                     |
| `color`                 | Add a new color to the assembly.                    |
| `edf`                   | Add a new EDF to the assembly.                      |
| `light`                 | Add a new non-physical light to the assembly.       |
| `material`              | Add a new material to the assembly.                 |
| `object`                | Add a new geometric object to the assembly.         |
| `object_instance`       | Instantiate an existing geometric object.           |
| `surface_shader`        | Add a new surface shader to the assembly.           |
| `texture`               | Add a new texture to the assembly.                  |
| `texture_instance`      | Instantiate an existing texture.                    |

#### 4.x. The `<bsdf>` Element

###### Description

The `<bsdf>` element instantiates a new Bidirectional Scattering Distribution Function.

###### Presence

There may be zero, one or many `<bsdf>` elements inside an `<assembly>` element.

###### Attributes

| Attribute               | Description                                         |
| :---------------------- | :-------------------------------------------------- |
| `name`                  | *Required attribute.* The name of the BSDF.         |
| `model`                 | *Required attribute.* The model of the BSDF.        |

#### 4.x. The `<scene>` Element

###### Description

The `<scene>` element is the root element for the description of the scene contents. All the elements that describes the contents or the appearance of the scene are children of the `<scene>` element. Inside the `<scene>` element, the order of the child elements is irrelevant.

###### Presence

There must be exactly one `<scene>` element in a project file.

###### Child Elements

| Element                 | Description                                         |
| :---------------------- | :-------------------------------------------------- |
| `assembly`              | Add a new assembly to the scene.                    |
| `assembly_instance`     | Instantiate an existing assembly.                   |
| `camera`                | Add a new camera to the scene.                      |
| `color`                 | Add a new color to the scene.                       |
| `environment`           | Add a new environment to the scene.                 |
| `environment_edf`       | Add a new environment EDF to the scene.             |
| `environment_shader`    | Add a new environment surface shader to the scene.  |
| `texture`               | Add a new texture to the scene.                     |
| `texture_instance`      | Instantiate an existing texture.                    |

<a name="annexes"/>
### 5. Annexes
