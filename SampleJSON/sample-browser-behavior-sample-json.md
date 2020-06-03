# Sample Browser Behavior for `sample.json` Files

This document describes how a "sample browser" is expected to interpret the
`sample.json` file included with each sample. It is written primarily for use
by the sample browser implementors, but can also be used by sample authors to
better understand the behavior of the sample browsers and how that impacts
their choices when writing their `sample.json` file.

There are currently four "sample browsers":

 * Eclipse samples browser plugin (Linux dev systems)
 * Visual Studio samples browser extension (Windows dev systems)
 * Visual Studio Code samples browser extension (all OSes)
 * `oneapi-cli` samples browser for command-line (all OSes)

Other sample browsers may be added in future releases.


## A Typical `sample.json` File

See the samples provided in the [`sample.json` Summary Specification and Examples](https://gitlab.devtools.intel.com/ecosystem-dev-programs/oneapi-toolkits/oneapi-code-sample-requirements-and-process/wikis/SampleJSON/.json-specification) document.


## `sample.json` Attribute Details

```
{
  "name": "<sample-name>",
  "description": "<sample-description>",
  "categories": ["<tab-name>/<component-name>/<sample-type>/<etc>", "..."],
  "toolchain": ["<compiler-list>", "..."],
  "languages": [{"<project-language>":{}}],
  "dependencies": ["<dependency-list>", "..."],
  "targetDevice": ["<target-device-list>", "..."],
  "sampleReadmeUri": "https://software.intel.com/my-custom-readme.html",
  "os": ["<supported-dev-host-list>", "..."],
  "altindex": true,
  "builder": ["<builder-id>", "..."]
}
```

> NOTE: Per the JSON specification: "A \[JSON\] array is an _ordered sequence_
of zero or more values." Meaning that you can rely on the order of array
elements, as seen by the various sample browsers, to be consistent with their
presentation in the `sample.json` file. [See the _Introduction_ in
rfc-7159](http://www.rfc-editor.org/rfc/rfc7159.txt) for reference. The order
of all other JSON elements is not guaranteed, only array elements.

The _ordered sequence_ characteristic of JSON arrays is taken advantage of by
several `sample.json` attributes as a way of specifying a priority order. Only
JSON array elements include this guaranteed _ordered sequence_ property. The
order of elements within an object are _not_ guaranteed.


### `"name"`

_This attribute is recognized by all sample browsers._

A string that contains the name of the sample for presentation by the sample
browser. There is no prescribed limit to the length of the string, but the
sample browser should clip presentation of any `"name"` string that is longer
than 50 characters.

```
IF (length of name > 50 characters)
    truncate displayed string to 50 characters in length ;
```


### `"description"`

_This attribute is recognized by all sample browsers._

A string that contains a short description of the sample, for presentation by
the sample browser. There is no prescribed limit to the length of the string,
but the sample browser should clip presentation of any `"description"` string
that is longer than 250 characters. Longer than this is likely to not display
well in the sample browser dialog which may also be displaying dependencies
and other informational bits that are relevant to the sample.

```
IF (length of description > 250 characters)
    truncate displayed string to 250 characters in length ;
```


### `"categories"`

_This attribute is recognized by all sample browsers._

Contains an array of "category string" elements, where each category string
follows this basic format:

`<tab-name>/<component-name>/<sample-type>/<etc>`

Defining more than one category string is unusual, most samples only need to
define a single category string element. That is, for the typical sample there
is only one string element defined in the `"categories"` array.

A category string defines the tree hierarchy to be displayed by the sample
browser, for presentation of the sample within a tree of all samples (ala a
directory of folders that contain an assortment of samples). The category
string does not include the name of the sample, only the tree path in which
the sample should be located. The precise meaning of each level in the tree is
subject to change, the template names shown above are for illustration only.

Providing multiple category strings in the `"categories"` array signals that
the sample is requesting to appear in more than one location within the
overall sample tree presented by the sample browser. That is, the sample is
requesting that it appear under more than one category; as stated above, this
is not a typical case.

The `'/'` characters within a category string define the tree hierarchy, they
separate nodes in the tree. A `'/'` character that starts or ends a category
string is considered to be an excess character. Duplicate `'/'` characters are
also considered to be excess. Excess characters are ignored by the sample
browser. This means that it is impossible to include the `'/'` character as
part of a sample category name.

If the UX/DX team prescribes specific meaning to nodes in the category tree
hierarchy (e.g., `<tab-name>` must always be named "Toolkits"), the sample
browser will validate those specific nodes. If a category string does not meet
the naming requirements defined by the UX/DX team the sample browser will
rename the category string to "Unknown" for that sample that is using
incorrect category names. This practice will make it easier to locate errant
`"categories"` attributes so we can quickly resolve the problem, without
restricting availability of the sample from our end-users.

> **NOTE:** In general, the UX/DX team is expected to provide guidelines regarding
the names and organization of all category tree node names. One specific
behavior the UX/DX team has requested is that the category tree is displayed
in alphabetical order; meaning the tree branches are alphabetized against
their peer branches, that is multiple branches of the same node are
alphabetized.

A sample browser should not inherently assume a tree with a limited depth.
However; there is a practical visual limit. For the purposes of
implementation, the sample browser should assume an infinite depth is
possible, but apply a finite depth that is specified by the UX/DX team and
which can be easily changed in your code. Also, apply a "safe limit" depth
that limits the the UX/DX limit.

```
sampleTreeLimitUI = <depth-specified-by-UX/DX-team> ;
sampleTreeLimitSafe = 10 ;

if( (sampleTreeLimitUI > sampleTreeLimitSafe) || (sampleTreeLimitUI < 2) )
    sampleTreeLimitUI = sampleTreeLimitSafe ;
```


### `"toolchain"`

_This attribute is only recognized by IDE sample browsers._

The `"toolchain"` attribute specifies the compiler(s) supported to build the
sample and has a default value of `"gcc"` on Linux and `"cl"` on Windows. If
multiple compilers are supported they are listed in preferential order.

Recognized compilers are:

 * `"dpcpp"`
 * `"icc"`
 * `"ifort"`
 * `"gcc"` (Linux only)
 * `"cl"` (Windows only)

In practice, this attribute provides two functions, when an IDE project is
created:

 * A compiler dependency list (i.e., compiler needed to build the sample).
 * The compiler to be used as the IDE "indexer" (aka "intellisense").

Using this field as a compiler dependency allows the sample browser to alert
the end user if there is an issue regarding the specified compiler(s). In most
cases an alert means the compiler(s) cannot be found, usually because it was
not installed or because the user's development environment is not properly
configured.

The `"toolchain"` attribute has no impact on the compiler that is actually
used to build the sample project. This is because the build files (e.g.,
Visual Studio project files, CMake build files, Makefile build files, etc.)
dictate which compiler is used to build the sample sources. Within an IDE
project there is a need to specify the compiler for managing the "indexer"
("intellisense") features that are provided by the IDE to aid developers in
the edit window. Thus, the `"toolchain"` attribute should normally match the
compiler that is being utilized by the build files provided with the sample.


### `"languages"`

_This attribute is recognized by all sample browsers._

> **NOTE:** This attribute may be simplified in a future oneAPI beta release.

The following array of objects have been defined. Only one is expected to be
specified in the `"languages"` array:

 * `{"c":{}}` (do not use, at this time)
 * `{"cpp":{}}`
 * `{"maven":{}}` (do not use, at this time)
 * `{"java":{}}` (do not use, at this time)
 * `{"javascript":{}}` (do not use, at this time)
 * `{"python":{}}`

At this time, only the `{"cpp":{}}` and `{"python":{}}` language objects are
relevant to the oneAPI sample feed and only the `oneapi-cli` sample browser
will deliver Python samples.

The Eclipse IDE sample browser will inspect the `{"cpp":{}}` language object
for the `"make"` property, but _only_ if it does not find a valid `"builder"`
attribute. This behavior has been _deprecated_ and will be removed from the
Eclipse IDE sample browser when it is confirmed that all Makefile samples are
utilizing the `"builder"` attribute to indicate a Makefile sample.

> **NOTE:** As of the beta06 release it should be safe to remove any
> reference to using the language object to indicate a Makefile project.

Following is an example of the _deprecated_ behavior described in the
paragraph above for designating a Makefile sample:

````
"cpp": {"properties": {"projectOptions": [{"projectType": "make"}] } }
````

> **NOTE:** Use the `{"cpp":{}}` object for C and C++ project types.

> **NOTE:** Support for specifying Fortran language samples will be available
> in a future iteration.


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
mapped to a oneAPI component directory. However, if it is preceded with
`pkg|` then it means check for the named package. 

The full syntax is:
```
pkg|<package-name>|<url>
```
where the `<url>` will be passed to the user in the event the package
is not found. The `<url>` is optional (though highly recommended). 

Example:
```
"dependencies":["pkg|mraa|https://github.com/intel-iot-devkit/mraa","mkl"]
```


#### compiler|

The compiler component contains three different compilers (dpcpp, icc and
fortran). If a sample needs ICC or Fortran, it can specify it exactly with
the `compiler|` dependency declaration. Normally, an entry in the
`"dependencies"` array is mapped to a oneAPI component folder. But if it
is preceded with `compiler|` then it can name a specific compiler (dpcpp,
icc, or fortran).

The full syntax is:
```
`compiler|<compiler-name>` 
``` 

Example:
```
"dependencies":["compiler|icc","mkl"]
``` 


### `"targetDevice"`

_This attribute is not currently recognized by any sample browsers._

> **NOTE:** This attribute is **under construction** and subject to change. What
is described below is proposed. The behavior will be updated as this option is
further refined.

This attribute is meant as a sample filter, not as a requirement of the
development system. It is intended to describe which hardware the sample is
meant to showcase. Use it to have the sample browsers filter the samples
presented to the end user; for example, by using check boxes to filter the
view of samples based on the `"targetDevice"` array.

Following are examples showing how the `"targetDevice"` attribute can be used
to filter samples displayed by the samples plugin:

 * CPU only - `"targetDevice": ["CPU"]`
 * CPU/GPU - `"targetDevice": ["CPU", "GPU"]`
 * CPU/FPGA - `"targetDevice": ["CPU", "FPGA"]`

The CPU attribute is used when the sample is meant to showcase special CPU
features.

An FPGA tutorial might only need “FPGA” as a `"targetDevice"`. You would need
either the emulator or a real FPGA to run the sample.

Alternatively, the "vector add" sample would list `"CPU"`, `"GPU"` and
`"FPGA"` since the generated kernel code is supported by all three hardware
devices.


### `"sampleReadmeUri"`

_This attribute is recognized by all sample browsers._

This optional string attribute specifies the location of an on-line,
publicly-available README file that describes the sample. It is only required
if the _default_ location of the sample's README file is not available.

> **NOTE:** The "sample aggregator" will attempt to automatically add this
attribute by providing a link to a README file located in your sample's
top-level Git folder.

If this attribute is not present, or is undefined, the "sample aggregator"
will assume that a README file located in the root of the sample's Git repo is
the desired sample README file. This auto-identified README file is presented
to the user as a link by the sample browser and, therefore, must be accessible
as a publicly available link that can be displayed in the user's local
browser.

For those situations where a sample's Git repo does not contain a useful
README file or _when the sample's Git repo is private and is not publicly
available_, this attribute can be used to point to an appropriate page that is
publicly available and germane to the sample. For example a sample-specific
page on the Intel Developer Zone:

```
`"sampleReadmeUri": "https://software.intel.com/my-custom-readme.html"`
```


### `"os"`

_This attribute is recognized by all sample browsers._

Supported array elements are:

 * `"linux"`
 * `"windows"`
 * `"darwin"`

The optional `"os"` attribute specifies on which OS a sample can be built
and run. You can use it to limit the sample's availability to a subset of
supported operating systems. If this value is not present it is assumed
the sample will compile and run on all supported operating systems.

Specifying all supported operating systems is equivalent to accepting the
default when the attribute is not present in your `sample.json` file.

> **NOTE:** The string "darwin" refers to the macOS operating system (aka
OSX), meaning that the sample can be built on and the resulting binary
can be run on an Apple Mac development system.

> **NOTE:** At this time, there is no support for importing samples into
the Apple Xcode development tools. Only command-line console application
development is supported by the oneAPI tools. The Xcode command-line
development tools _are_ required as adjunct tools by the Intel compiler.


### `"altindex":true`

_This optional attribute is only recognized by the Eclipse sample browser._

The `"altindex"` attribute is optional. It is meant for dealing with special case problems associated with the Eclipse "intellisense" feature. The only value defined for this attribute is `true`. If present, this attribute forces the Eclipse sample browser to configure the Eclipse indexer to use an alternate indexing scheme, rather than the scheme prescribed by the preferred toolchain compiler specified by the `"builder"` attribute. 

This attribute is a temporary solution, meant to be used only until the problems encountered when using the preferred builder have been resolved. This attribute _does not_ impact the compiler that is used to actually build the sample, it only impacts the indexer feature that manages how potential errors are displayed in the edit window (aka "intellisense). In other words, the `"builder"` attribute is still used to define the actual toolchain specified in the Eclipse C/C++ project, it's presence will result in some specific "overrides" of the default indexer configuration that are designed to eliminate false positives generated by a faulty indexer.

> **NOTE:** Sample authors should never add the `"altindex"` attribute to their `sample.json` files unless they have been directed to do so by the SIP IDE team. Such a directive would likely happen via a merge request for a specific sample in your git repo.


### `"builder"`

_This attribute is only recognized by IDE sample browsers._

The optional "builder" attribute is only meaningful for IDE sample browsers
(e.g., Eclipse and Visual Studio). The `oneapi-cli` sample browser copies the
selected sample into a folder on the user's disk and leaves the tasks of
building and running the sample to be performed at the CLI by the user. When
using `oneapi-cli` the user's build options will depend on what build
instructions have been provided within the sample project (CMakeLists.txt,
Makefile, etc.).

> **NOTE:** The preferred build tool is CMake, because it works well across
Windows, Linux and Mac operating systems and with a variety of compilers.

> **NOTE:** The preferred build tool is CMake, because it works well across
Windows, Linux and Mac operating systems and with a variety of compilers.

Recognized `"builder"` tool name IDs are (in no particular order):

 * `"cli"` (see notes below)
 * `"ide"` (Visual Studio only)
 * `"make"` (Linux and Mac only)
 * `"cmake"` (default)

The presence of the `"cli"` array element (located anywhere in the `"builder"`
array) causes the sample to be ignored by IDE sample browsers. See the example
notes, below, for more details.

The `"ide"` builder implies that the sample contains IDE-specific project
files that will be used to manage building the sample (e.g., a set of Visual
Studio solution and project files are included in the root of the sample).

Specifying `"make"` means this sample includes a `Makefile` or `makefile`
build file in the sample's root folder.

> **NOTE:** The Visual Studio sample browser does not support make projects,
which means only the Eclipse IDE will generate a Makefile project.

> **NOTE:** Visual Studio Code (aka VSCode) is not considered an "IDE" and,
therefore, the VSCode sample browser does not support the "ide" builder
label. VSCode is a smart editor and is best used in conjunction with
command-line development tools. This means that VSCode Workspace settings
are not currently supported if they are included with a sample project.

The  default builder is `"cmake"` and applies if the the `"builder"` attribute
is not provided, is not recognized, or if the conditions needed to satisfy the
specified builder(s) are not satisfied (e.g., no IDE project files are found,
no Makefile is found, etc.). Specifying or defaulting to `"cmake"` means a
`CMakeLists.txt` file can be found in the root of the sample.

Providing an array of `"builder"` strings means you can specify a priority of
builders. For example, if only Visual Studio solution and project files
(<proj-name>.sln, etc.) are provided with your sample, specifying `"ide"` will
work on Windows but not on Linux, because Visual Studio is only supported on
Windows. In that case, providing a `CMakeLists.txt` file insures that the
default builder, `"cmake"`, will be selected for non-Windows builds. Removing
the `"builder"` attribute entirely means any IDE-specific build file(s)
included with your sample will be ignored, because `"cmake"` is the default
builder.

> **NOTE:** The Eclipse sample browser does not support importing Eclipse project
files (`.project` and `.cproject`). There are significant problems associated
with the management of Eclipse projects created by importing externally
provided Eclipse project files, due to problems with the internal design of
the Eclipse project management system.

The `"builder"` attribute can be confusing. The following examples show how
Eclipse and Visual Studio will interpret a list of "builder" attribute array
elements (array elements are evaluated in order of their appearance in the
array, except "cli"). The \[^#\] notation indicates a footnote:

```
"builder": ["<builder-id>", "cli", "<builder-id>"]
IF ( ("cli" is present anywhere in array) && (IDE sample browser) )[^1]
    ignore the sample, do not present it in the list of IDE samples
```

```
"builder": ["ide"]
IF (IDE project files are available in the sample, use them)[^2]
ELSE (create an IDE CMake project, default action)[^4]
```

```
"builder": ["ide","cmake"]
IF (IDE project files are available in the sample, use them)[^2]
ELSE (create an IDE CMake project, default action)[^4]
```

```
"builder": ["ide","make"]
IF (IDE project files are available in the sample, use them)[^2]
ELSE IF (Makefile or makefile is present, create an IDE Makefile project)[^3]
ELSE (create an IDE CMake project, default action)[^4]
```

```
"builder": ["make"]
IF (Makefile or makefile is present, create an IDE Makefile project)[^3]
ELSE (create an IDE CMake project, default action)[^4]
```

```
IF ("builder" attribute is not present or is invalid)
    create an IDE CMake project[^4]
```

#### FOOTNOTES to the `"builder"` attribute examples:

\[^1\]: The "cli" string causes the sample to be ignored by IDE sample browsers.
This means the sample will _only_ be presented by the `oneapi-cli` sample
browser and VSCode. This should be used only when the sample is suitable for
building at the CLI. For example, Python samples are not supported by either
the Visual Studio or Eclipse sample browsers.

\[^2\]: At this time, the only native IDE project files that are supported are
Visual Studio solution/project files. Eclipse project files, if present, will
be ignored. This feature has not been implemented by the Eclipse samples
browser.

\[^3\]: IDE Makefile projects are only supported by Eclipse on Linux. Visual
Studio has inconsistent support for IDE Makefile projects. Additionally, it is
very difficult to create cross-OS makefiles in addition to making them work
well with both Linux/Unix make and Microsoft nmake.

\[^4\]: CMake is the default IDE project type. Obviously, if the IDE defaults
to creating an IDE CMake project it is assumed there are appropriate CMake
build files included with the project, otherwise that IDE CMake project will
not work when the user attempts to build it. Regardless, if requested, or
due to selection as the default builder, the sample browser should create a 
CMake project, so the end-user can, at minimum, review the sample code.

> **NOTE:** CMake is the preferred builder. When creating an IDE CMake project
the CMake files that are used to build at the CLI are the same CMake files that
are used by the IDE CMake project. Both Eclipse and Visual Studio support IDE
CMake projects. CMake is the best way to insure that the build results a user
gets at the CLI is consistent with those they get when using a supported IDE.

When creating an IDE CMake project in Visual Studio a "hybrid" Visual Studio
CMake project is created. The user interacts with it just like a Visual Studio
MSBuild project, with many build features accessible via the standard Visual
Studio project interface. Support for IDE CMake projects is built into Visual
Studio and is actively developed and supported by Microsoft for both Windows
and Linux targets (think WSL on Windows 10).

Following is a pseudo-code example of how the sample browser should parse the
`"builder"` array (`break` means leave the `for` loop):

```
if( "builder" array contains "cli" )
   quit and do not display the sample
 
projType = "cmake"
for( i = 0; builder[i] != ""; i++ ) {
  if( builder[i] is something IDE can implement ) {
    projType = builder[i]
    break 
  }
}
```
