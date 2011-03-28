##More image plugins

OIIO uses a plugin system to implement input/output of individual image file formats. It would be great for somebody to write additional plugins to expand the range of formats we allow.
High-priority formats include RLA, PSD, finishing the Cineon plugin, GIF, XBM/XPM, DICOM. Other formats would be welcome, too, including various RAW camera formats.

Volunteers need not implement all of these. Doing just one important/hard one, or 2 medium difficulty ones would be a great summer project. Also, we may accept more than one student working on format plugins, if they are working on different ones.

Hint: don't submit a proposal that cuts and pastes from the previous paragraphs. If you want to write plugins, decide exactly which ones and justify your choice -- WHY that format is strategically important to OIIO, who uses it, what is involved in supporting it well, what is your strategy for implementation.

Requirements: C++, knowledge of (or willingness to learn) the picayune details of one or more image file formats.


##Overhaul iprocess

We have a really lame command-line utility called "iprocess" that looks like it was the beginning of an image processing utility that was abandoned after about a week of work.  It's in a sorry state.

This project would Refactor iprocess into a generic tool that will process an arbitrary chain of image processing commands (leveraging ImageBufAlgo).  The command-line argument parser will probably need to
be extended to handle optional and positional arguments.  It's possible that in the process, the best approach is to combine iprocess and iconvert into one program, but there is some debate about whether that's a good idea (and we would want you to be part of that debate).


##Image algorithms

Add a variety of image processing algorithms to ImageBufAlgo.h.  A great example would be resizing with good filter control, arbitrary rotation, etc.  This could be combined with a significant overhaul of the iprocess utility.  Applicants should be prepared to propose a specific set of operations, with justifications for selecting them as well as a thorough understanding of the implementation details.

Requirements: C++, knowledge of image processing and sampling.

##iv viewer thumbnail view

Enhancement to the iv viewer to add a thumbnail view window for managing multiple images simultaneously. We want a separate window that shows thumbnails of the loaded images, selection of a subset of loaded images from thumbnails, and extension of various exting operations to apply to multiple selected images.

Requirements: C++, Qt.

##iv color profiles/LUTs
Implement professional quality color reproduction for the iv viewer. Sub-projects may include:

* Integration of [OpenColorIO](http://www.opencolorio.org/), if anything is left to do.
* Correct handling of the AdobeRGB, Rec709, and KodakLog (we draw linear, gamma-corrected, and sRGB properly now).
* Use of ICC profiles to tune to the specific display.
* Tone mapping (one or more algorithms) for decent representation of high-dynamic-range (HDR) images on standard displays.

Requirements: C++, some Qt, some GLSL, knowledge of the principles of color science.

##Caching for writable ImageBuf's

Our ImageBuf class currently is very good a using the ImageCache underneath for ImageBuf's that are only being read, but any time you write into an ImageBuf, the whole thing has to reside in memory. It would be great to restructure ImageBuf/ImageCache so that it was possible to also *write* huge images without their needing to stay resident in RAM.

Requirement: C++, strong algorithmic skills

##Shadow mapping

The TextureSystem component of OpenImageIO does great 2D texture sampling and directional environment mapping.  There are API calls that imply that it should be able to do shadow map lookups, but this is currently unimplemented.  It would be great for somebody to make that work so that renderers using OIIO could count on it for shadow mapping.

Requirement: C++, knowledge of computer graphics and shadow mapping techniques


##Procedural and REST-ful images

An ImageInput doesn't need to read a file -- it can come up with any method it likes to generate the pixels. There are all sorts of handy procedural images that could be useful: ramps, Perlin noise, etc. One wrinkle on this is that we may need to pass information to the ImageInput about such things as resolution requested. We've discussed support for "REST-ful" names like looking up texture from an image named "perlin?res=4096" and the perlin plugin would know how to decode this into a request for a particular maximum resolution.

Requirement: C++, good imagination

##maketx enhancements

"maketx" is our tool to turn image files into tiled, multiresolution texture maps.
There are several maketx projects that would be very helpful:

* Memory efficiency: it would be nice to have maketx able to convert truly huge ("gigapixel") images while keeping a reasonable memory footprint. Currently, it needs to hold at least the top level of the mipmap entirely in memory.
* Conversion of various environment map formats: it would be nice to have modes where a variety of environment map formats (spherical, light probes, etc.) could be converted into either latlong or cube map.

Requirements: C++, some knowledge/interest of texture mapping issues.

##OIIO plugins for Firefox or Chrome

This would give CG companies ability to view high-end 'Hollywood' file formats (and correct metadata handling!) in their browsers. It's a bit whimsical, but it might be a good SOC candidate.
Requirements: Experience writing Firefox or Chrome plugins.

##Android port

Sure, why not? I don't know if this is even remotely feasible. But it might be a fun thing to have working.

##Your idea

Go ahead and suggest something else. Also, there's a much more extensive list of smaller and lower-priority tasks that can be found in our ticket system.