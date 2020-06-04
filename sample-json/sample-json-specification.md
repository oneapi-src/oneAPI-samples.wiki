# `sample.json` Specification

Each sample requires a `sample.json` file that is used by the _sample
browsers_ and the _sample aggregator_ to determine how to name and describe a
sample, as well as how to create a buildable project. The `sample.json` file
is located in the root of your sample.

> **NOTE:** If you are not ready to distribute your sample via the sample
  browsers, do not include a file named `sample.json` in your sample's top-level
  project folder. The presence of the `sample.json` file tells the "sample
  aggregator" to prepare a sample for delivery by the sample browsers.


## Examples

For most samples, your `sample.json` will look like one of the following
examples:


### CMake Sample with Visual Studio Project Files

This sample includes a `CMakeLists.txt` file as well as predefined Visual
Studio solution and project files. It will result in the following project
types, depending on the _sample browser_ used to create the project:

 * `oneapi-cli         >` clones sample to the disk for CLI builds.
 * `Eclipse            >` creates an Eclipse cmake4eclipse project.
 * `Visual Studio      >` imports the Visual Studio solution.
 * `Visual Studio Code >` clones sample to the disk vis-à-vis CLI builds.

```JSON
{
  "name": "My CMake or Visual Studio Sample",
  "description": "Simple CMake or Visual Studio project...",
  "categories": ["UI/UX/Defined/Category/List"],
  "os": ["linux","windows"],
  "builder": ["ide","cmake"],
  "languages": [{"cpp":{}}],
  "toolchain": ["dpcpp"]
}
```

`"os": ["linux","windows"]` means the the sample is buildable on Windows and
Linux development systems.

`"builder": ["ide","cmake"]` means an IDE sample browser (e.g., Visual Studio)
will check for IDE-specific project files and import the project. If there are
no compatible IDE project files, the IDE sample browser will create an
IDE-specific CMake project, instead.

> **NOTE:** Only the Visual Studio sample browser checks for and imports
  project and solution files. Neither the Eclipse sample browser nor the VSCode
  sample browser support importing IDE-specific project files. They will,
  however, import cmake and make projects.

`"toolchain": ["dpcpp"]` means the IDE project created will use the DPC++
compiler to "index" the sample project (i.e., to drive the "Intellisense"
feature in the IDE).


### Makefile Sample with Visual Studio Project Files

This sample includes a `Makefile` (or `makefile`) build file as well as
predefined Visual Studio solution and project files. It will result in the
following project types, depending on the _sample browser_ used to create the
project:

 * `oneapi-cli         >` clones sample to the disk for CLI builds.
 * `Eclipse            >` creates an Eclipse cmake4eclipse project.
 * `Visual Studio      >` imports the Visual Studio solution.
 * `Visual Studio Code >` clones sample to the disk vis-à-vis CLI builds.

```JSON
{
  "name": "My Make or Visual Studio Sample",
  "description": "Building with make or a Visual Studio project...",
  "categories": ["UI/UX/Defined/Category/List"],
  "dependencies": ["mkl"],
  "os": ["linux","windows","darwin"],
  "builder":["ide","make"],
  "languages": [{"cpp":{}}],
  "toolchain": ["icc"]
}
```

`"dependencies": ["mkl"]` means the _sample browser_ will check to see if the
"mkl" component is installed and will issue a warning if it is not found. It
will not stop the creation of the sample project nor prevent the user from
attempting to build the sample if any of the listed dependent components are
not found.

`"os": ["linux","windows","darwin"]` means the the sample is buildable on
Windows, Linux and macOS (Darwin) development systems.

`"builder": ["ide","make"]` means an IDE sample browser (e.g., Visual Studio
or Eclipse) will check for IDE-specific project files and use them. If there
are no compatible IDE project files, the IDE sample browser will create an
IDE-specific Makefile project, instead.

> **NOTE:** Only the Visual Studio sample browser checks for and imports
  project and solution files. Neither the Eclipse sample browser nor the VSCode
  sample browser support importing IDE-specific project files. They will,
  however, import cmake and make projects.

`"toolchain": [icc"]` means the IDE project created will use the ICC compiler
to "index" the sample project (i.e., to drive the "Intellisense" feature in
the IDE).


### CMake Only Sample

This sample includes a `CMakeLists.txt` file. It does _not_ contain any
IDE-specific project files. It will result in the following project types,
depending on the _sample browser_ used to create the project:

 * `oneapi-cli         >` clones sample to the disk for CLI builds.
 * `Eclipse            >` creates an Eclipse cmake4eclipse project.
 * `Visual Studio      >` imports the Visual Studio solution.
 * `Visual Studio Code >` clones sample to the disk vis-à-vis CLI builds.

```JSON
{
  "name": "My CMake Sample",
  "description": "How to build CMake using Visual Studio...",
  "categories": ["UI/UX/Defined/Category/List"],
  "os": ["linux","windows"],
  "builder": ["cmake"],
  "languages": [{"cpp":{}}],
  "toolchain": ["dpcpp"]
}
```

`"os": ["linux","windows"]` means the the sample is buildable on Windows and
Linux development systems.

`"builder": ["cmake"]` means an IDE sample browser (e.g., Visual Studio or
Eclipse) will create an IDE-specific CMake project, ignoring any IDE-specific
project files that might be present in the sample.

`"toolchain": ["dpcpp"]` means the IDE project created will use the DPC++
compiler to "index" the sample project (i.e., to drive the "Intellisense"
feature in the IDE).


### Makefile Only Sample

This sample includes a `Makefile` and does _not_ contain any IDE-specific
project files. It will result in the following project types, depending on the
_sample browser_ used to create the project:

 * `oneapi-cli         >` clones sample to the disk for CLI builds.
 * `Eclipse            >` creates an Eclipse cmake4eclipse project.
 * `Visual Studio Code >` clones sample to the disk vis-à-vis CLI builds.

```JSON
{
  "name": "My Makefile Sample",
  "description": "How to build a Makefile sample on Linux...",
  "categories": ["UI/UX/Defined/Category/List"],
  "os": ["linux","darwin"],
  "builder": ["make"],
  "languages": [{"cpp":{}}],
  "toolchain": ["dpcpp"]
}
```

`"os": ["linux","darwin"]` means the the sample is buildable on Linux
development and macOS ("Darwin") systems.

> **NOTE:** Makefile samples are currently only supported on Linux and macOS
  systems.

`"builder": ["make"]` means an IDE sample browser (e.g., Visual Studio or
Eclipse) will create an IDE-specific user-managed Makefile project, ignoring
any IDE-specific project files that might be present in the sample.

`"toolchain": ["dpcpp"]` means the IDE project created will use the DPC++
compiler to "index" the sample project (i.e., to drive the "Intellisense"
feature in the IDE).


### Common (Shared) Folder Sample

_This sample builds on the "CMake Only Sample" above, but does not require
that the sample be a CMake sample; it can be of any type of sample, CMake is
being used for illustration._

This sample assumes that the public git repo where the sample is stored
contains multiple samples that _share_ one or more _common_ folders and/or
files. If you were to clone the sample repo you would get multiple samples
with a top-level CMakeLists.txt file that is used to build any or all of the
samples. When building those samples they would utilize the _common_ folder,
as a library or shared source, etc.

In addition to the JSON entries that are needed to describe the sample, a
special `"commonFolder"` object must be defined and included in the
`sample.json` file:

```JSON
{
  "name": "My Common Folder CMake Sample",
  "description": "A sample derived from a repo with shared folders.",
  "categories": ["UI/UX/Defined/Category/List"],
  "os": ["linux","windows","darwin"],
  "builder": ["cmake"],
  "languages": [{"cpp":{}}],
  "toolchain": ["dpcpp"],
  "commonFolder": {
    "base": "..",
    "include": [
      "sample-folder-name",
      "common-folder-name",
      "another-common-folder-name",
      "CMakeLists.txt",
      "README.md"
    ],
    "exclude": [
      "sample-folder-name/test.sh"
    ]
}

}
```

`"commonFolder": {}` is a container in which to include the `"base"`,
`"include"` and `"exclude"` properties. The `commonFolder` property is
optional, meaning that only samples that require this _common folder_ feature
need to provide it.

`"base": <string>` specifies the location of the "top folder" in the sample
relative to the sample's `sample.json` file. Think of it as the "cwd" for the
folder and/or file names listed by the `"include"` and `"exclude"` properties.
This property is required if the `"commonFolder"` object is present.

> **NOTE:** It would be very unusual to see a `"base"` property that specifies
  something other than the `".."` string. The typical "common folder sample"
  has only one level above the sample. If there were more levels to the "top"
  of the sample folder structure, it would look like `"../.."` and so on.

`"include":[<array>,<of>,<strings>]` represents a list of items (folders or
files) that are named relative to the `"base"` property and will be _included_
in the sample that is delivered by the various sample browsers. This property
is required if the `"commonFolder"` object is present.

> **NOTE:** The folder that contains the core sample source must be explicitly
  named (e.g., `sample-folder-name` above), in addition to any files and folders
  located outside of the sample folder. Specifying a folder in the "include"
  property means that the named folder and all files and folders within that
  named folder are included as part of the sample. Specifying a file in the
  `"include"` property only includes that file. This property is required if the
  `"commonFolder"` object is present, it is expected to reference at least one
  folder, the sample folder.

`"exclude":[<array>,<of>,<strings>]` represents a list of items (folders or
files) that are named relative to the `"base"` property and are _excluded_
from the sample that is delivered by the various sample browsers. This
property is optional.

> **NOTE:** If a folder or file is named by both the `"include"` and the
  `"exclude"` property the `"exclude"` property wins. That is, regardless of a
  folder or file's presence in the `"include"` array, the `"exclude"` array has
  priority. Like the `"include"` property, naming a folder in the `"exclude"`
  property means that folder and all sub-folders and files contained within it
  are excluded.


### CLI Only Sample

This sample may include a variety of build files _(including a CMake build
file is highly recommended)_. It does not require IDE-specific project files
or IDE-specific `sample.json` attributes. It will result in the following
project types, depending on the _sample browser_ used to create the project:

 * `oneapi-cli         >` clones sample to the disk for CLI builds.
 * `Eclipse            >` ignores the project (not visible in sample tree).
 * `Visual Studio      >` ignores the project (not visible in sample tree).
 * `Visual Studio Code >` clones sample to the disk vis-à-vis CLI builds.

```JSON
{
  "name": "My CLI Sample",
  "description": "How to create a CLI-only sample...",
  "categories": ["UI/UX/Defined/Category/List"],
  "os": ["linux","windows","darwin"],
  "builder": ["cli"],
  "languages": [{"cpp":{}}]
}
```

`"os": ["linux","windows","darwin"]` means the the sample is buildable on
Windows, Linux and macOS ("Darwin") development systems.

`"builder": ["cli"]` means the the sample is only visible in the oneapi-cli
and Visual Studio Code sample browsers. Including `"cli"` in the "builder"
array will cause the IDE sample browsers (Visual Studio and Eclipse) to ignore
the sample; meaning they will not display a "cli" sample in their tree of
available samples.


## `sample.json` Attribute Summary

In addition to the attributes shown in the examples above, there are
additional `sample.json` fields that can be used to direct the _sample
browsers_ regarding the nature of the sample project to be created. These
attributes are summarized below.

A detailed description of the `sample.json` attributes can be found in the
[Sample Browser Behavior Specification](./sample-browser-behavior.md).

> **NOTE:** Do not copy and paste this `sample.json` file into your sample
  project. Several of the object attributes contain lists of possible values;
  in most cases those lists will not be appropriate to your sample.

```JSON
{
  "name": "<sample-name>",
  "description": "<sample-description>",
  "categories": ["Toolkit/<toolkit_name>/<component_name>/<sample_type>"],
  "toolchain": ["dpcpp", "icc", "gcc", "cl"],
  "languages": [{"c":{}}, {"cpp":{}}, {"maven":{}}, {"java":{}}, {"javascript":{}}, {"python":{}}],
  "dependencies": ["mkl", "tbb", "mpi", "vtune", "..."],
  "targetDevice": ["CPU", "GPU", "NNP", "FPGA"],
  "sampleReadmeUri": "https://software.intel.com/my.custom.readme.html",
  "os": ["linux", "windows", "darwin"],
  "builder": ["cli", "ide", "make", "cmake"],
  "altindex": true
}
```

### `"name"`

The name of your sample, which will be presented by the _sample browser_.


### `"description"`

A short (one or two sentences) describing your sample, which will be presented
by the _sample browser_.


### `"categories"`

Samples are presented within the _sample browsers_ in a tree view, where
categories are represented as linked nodes and sample names are leaf nodes.
The category string defines the location of your sample within this tree
hierarchy, as displayed by the sample browser. Think of it as a directory tree
of samples. The categories string does not include the name of the sample,
only the tree path in which the sample should be located.

See [this sample tree](./sample-json-categories-array.md) for an example of
how the `"categories"` array works.

Multiple array entries are supported and should be used when there is a need
to show the same sample in multiple locations in the sample browser tree.


### `"toolchain"`

The `"toolchain"` attribute specifies the compiler needed to build the samples
and has a default value of `"gcc"` on Linux and `"cl"` on Windows, if not
present. If multiple compilers are supported they can be listed (in
preferential order).


### `"languages"`

At this time, only the `{"cpp":{}}` and `{"python":{}}` language objects are
relevant to the oneAPI sample feed and only the `oneapi-cli` sample browser
will deliver Python samples.


### `"dependencies"`

_This attribute is recognized by all sample browsers._

The `"dependencies"` array specifies which tools or "components" are needed to
build and run your sample. The names of the dependent components match their
installed directory names (e.g. "mkl", "tbb", "vtune", etc.).

A test is performed by the sample browsers to determine if the required
dependencies have been installed and are present on a user's development
system. If one or more dependencies are found to be missing, an appropriate
warning is presented to the user when they are viewing and/or creating a
sample project based on the sample. Lack of a dependency does not prevent a
project from being created, it simply serves as a way to let the user know
that the new sample project may not build or run correctly until they have
resolved the missing dependencies.


#### pkg|

On Linux, external dependencies can also be asserted via package config
(`pkg-config`). Normally, an entry in the `"dependencies"` array is simply
mapped to a directory. But if it is preceded with `pkg|` then it can name a
package. The full syntax is:

`pkg|<package-name>|<url>`

where the `<url>` will be passed to the user in the event the package is not
present. The `<url>` is optional (though recommended).

Example:
```
"dependencies":["pkg|mraa|https://github.com/intel-iot-devkit/mraa","mkl"]
```


#### compiler|

The compiler component contains three different compilers (dpcpp, icc and
fortran). If a sample needs ICC or Fortran, it can specify it exactly with the
`compiler|` dependency declaration. Normally, an entry in the `"dependencies"`
array is simply mapped to a directory. But if it is preceded with `compiler|`
then it can name a specific compiler (dpcpp, icc, or fortran).

`compiler|<compiler-name>`

Example:
```
"dependencies":["compiler|icc","mkl"]
```


### `"targetDevice"`

This attribute is meant as a sample filter, not as a requirement of the
development system. It is intended to describe which hardware the sample is
meant to showcase. Use it to have the sample browsers filter the samples
presented to the end user; for example, by using check boxes to filter the
view of samples based on the `"targetDevice"` array.


### `"sampleReadmeUri"`

This optional string can be used to reference a non-default publicly available
readme file location. Typically this is used when the README.md in the sample
repo is not publicly available or is not an appropriate readme for the sample.
For example:

`"sampleReadmeUri": "https://software.intel.com/my.custom.readme.html"`

If no `"sampleReadmeUri"` is provided, the _sample aggregator_ will attempt to
automatically create this attribute by providing a link to a README file
located in your sample's top-level Git folder.


### `"os"`

The optional `"os"` string specifies that a sample can only be built and run
on a subset of the supported OSes. If this value is not included in your
`sample.json` file it is assumed the sample will compile and run on _all_ OSes
supported by the toolkits for that release. Default expected values are shown
in the example above, but can change with later updates.


### `"builder"`

The optional `"builder"` attribute indicates the preferred builder. The
default builder is `"cmake"` and applies if the the `"builder"` attribute is
not provided, the content of the "builder" array is not recognized or the
conditions needed to satisfy the specified builder(s) are not satisfied (e.g.,
"ide" specified but no IDE project files are found, etc.). More than one
"builder" can be specified in the "builder" array; the order of the array
elements is important, as the samples browsers will evaluate the list of
provided builders in the order presented by the array.

> **NOTE:** If a builder is specified in the "builder" array without the
  corresponding build files needed to build the sample, that builder will be
  ignored by the sample browser.

An `"ide"` builder value means the sample contains IDE-specific project files
that will be imported into the IDE and used to perform and manage the build
(e.g., a Visual Studio solution file or an Eclipse project file is included in
the root of the sample).

> **NOTE:** Only the Visual Studio sample browser checks for and imports
  project and solution files. Neither the Eclipse sample browser nor the VSCode
  sample browser support importing IDE-specific project files. They will,
  however, import cmake and make projects.

Specifying `"make"` means the sample includes a `Makefile` or `makefile` in
the sample's root folder.

> **NOTE:** Makefile samples are not supported on Windows systems, at this
  time, due to the difficulty insuring that your makefile will work properly
  with `nmake` on Windows and with `make` on Linux and macOS systems.

Specifying `"cmake"` (the default builder) means this is a CMake-managed
project and there is a `CMakeLists.txt` file in the root of the sample.
Calling `"cmake"` the default builder means that even if a CMakeLists.txt file
is not provided in the sample's root folder, the sample browser will still
attempt to create a CMake project, but it will likely not be buildable.

Specifying `"cli"` anywhere in the "builder" array list makes the sample
visible only in the oneapi-cli tool (the CLI sample browser) and Visual Studio
Code; meaning the IDE sample browsers (Visual Studio and Eclipse) will ignore
the sample and will not display it in their list of available samples.

> **NOTE:** See the examples at the beginning of this page for typical usage.
  For a more detailed description, see the `"builder"` section of the [Sample
  Browser Behavior](./sample-browser-behavior.md) wiki page.


### `"altindex":true`

The optional `"altindex"` attribute is meant for handling special case
problems associated with the Eclipse "intellisense" feature. The only value
defined for this attribute is `true`. If present, this attribute instructs the
sample browser to configure the Eclipse indexer to use an alternate indexer
setup, rather than using the preferred toolchain compiler specified by the
`"builder"` attribute. Using this attribute is considered a temporary
solution, until the problems encountered when using the preferred builder are
resolved. This _does not_ impact the compiler that is used to actually build
the sample, it only impacts the indexer feature that manages how potential
errors are displayed in the edit window (aka "intellisense).

> **NOTE:** Do not add the `"altindex"` attribute to your `sample.json` file
  unless you have been directed to do so by the IDE team. A request to add this
  flag would likely happen through a merge request, via your sample's git repo.
