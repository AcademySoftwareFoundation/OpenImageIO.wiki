##More image plugins

OIIO uses a plugin system to implement input/output of individual image file formats. It would be great for somebody to write additional plugins to expand the range of formats we allow.
High-priority formats include RLA, PSD, finishing the Cineon plugin, GIF, XBM/XPM, DICOM. Other formats would be welcome, too, including various RAW camera formats.

Volunteers need not implement all of these. Doing just one important/hard one, or 2 medium difficulty ones would be a great summer project. Also, we may accept more than one student working on format plugins, if they are working on different ones.

Hint: don't submit a proposal that cuts and pastes from the previous paragraphs. If you want to write plugins, decide exactly which ones and justify your choice -- WHY that format is strategically important to OIIO, who uses it, what is involved in supporting it well, what is your strategy for implementation.  Be prepared to discuss the tricky parts (example: if you want to write a plugin for a palette-only format, how are you going to decimate the color space when outputting a "full-color" buffer?).

Requirements: C++, knowledge of (or willingness to learn) the picayune details of one or more image file formats.


##Overhaul iprocess and/or implement image algorithms.

We have a really lame command-line utility called "iprocess" that looks like it was the beginning of an image processing utility that was abandoned after about a week of work.  It's in a sorry state.

This project would refactor iprocess into a generic tool that will process an arbitrary chain of image processing commands (leveraging ImageBufAlgo).  The command-line argument parser will probably need to
be extended to handle optional and positional arguments.  It's possible that in the process, the best approach is to combine iprocess and iconvert into one program, but there is some debate about whether that's a good idea (and we would want you to be part of that debate).

This improved command-line program would need to actually perform some of the most useful image operations.  (Which may need to first be implemented in ImageBufAlgo.h and related files).  We don't aim to be a comprehensive image processing or compositing program.  But a basic tool that would allow things like basic cut/paste, cropping, channel selection, "over" compositing, high-quality rotations and resizing, tone mapping, etc., would be very helpful.

Applicants should be prepared to propose a specific set of operations, with justifications for selecting them as well as a thorough understanding of the implementation details.  Be sensitive when proposing algorithms -- we'll prefer proposals that make a solid but incremental and sensible step forward for OIIO and that are likely to be widely useful (especially for OIIO's active user base of VFX studios).  Proposing to implement a fancy algorithm from your thesis, that nobody has heard of and has no obvious VFX use, is in many ways less interesting to us than something simple but undeniably useful, such as a blazingly fast super high quality resize operation.  

I like to explain that OIIO (like any software) is like a jigsaw puzzle in the process of being put together.  You want to add a piece or two.  It's better to find and add a piece that attaches directly to the clump we have already assembled than to start working on a part far away from where the rest of us are working.

Requirements: C++, knowledge of image processing and sampling.

##iv viewer thumbnail view

Enhancement to the iv viewer to add a thumbnail view window for managing multiple images simultaneously. We want a separate window that shows thumbnails of the loaded images, selection of a subset of loaded images from thumbnails, and extension of various exting operations to apply to multiple selected images.

Requirements: C++, Qt.

They key to the thumbnail view project is going to be a few details, I think:

1. The graphical design -- Is it a separate window? a sidebar? a togglable view in the main window?  What resolution should the thumbnails appear?  Should they be scalable?  Should there be a visual cue to indicate that the image has multiple subimages or MIPmap levels?  Or other important things about the image?

2. Functionality -- Exactly what operations are allowed on the thumbnail icons themselves?  Can you reorder the image stack by manipulating the thumbnails?  Can you select more than one thumbnail at a time, and if so, what operations that we do in iv make sense to operate on multiple images at once?

4. The data and I/O management problem -- some image formats have embedded thumbnails, but what if they are not the resolution of our thumbnail display?  What do you do with a 4096 x 4096 image that has no embedded thumbnail - does it need to read the whole thing in?  Is there a strategy for generating the thumbnail view that doesn't cause iv to pause for while reading all the images? Should there be a "placeholder" for thumbnails not easily available?  Should there be a separate thread to generate unavailable thumbnails in the background without holding everything else up? Should thumbnails be cached on disk somewhere so big thumbnail-less files don't need to regenerate them every time, and if so, how will we know when it's out of date or needs to be reclaimed?

A good proposal would lay out a comprehensive design for how it all should work, with justifications for the design decisions and a concrete plan of attack.


##iv color profiles/LUTs
Implement professional quality color reproduction for the iv viewer. Sub-projects may include:

* Integration of [OpenColorIO](http://www.opencolorio.org/), if anything is left to do.
* Correct handling of the AdobeRGB, Rec709, and KodakLog (we draw linear, gamma-corrected, and sRGB properly now).
* Use of ICC profiles to tune to the specific display.
* Tone mapping (one or more algorithms) for decent representation of high-dynamic-range (HDR) images on standard displays.

Requirements: C++, some Qt, some GLSL, knowledge of the principles of color science.

##Caching for writable ImageBuf's

Our ImageBuf class currently is very good a using the ImageCache underneath for ImageBuf's that are only being read, but any time you write into an ImageBuf, the whole thing has to reside in memory. It would be great to restructure ImageBuf/ImageCache so that it was possible to also *write* huge images without their needing to stay resident in RAM.

They key to this is a detailed proposal that foresees all the tricky design decisions: where do the tiles reside when paged out? how will they be cleaned up after exit?  after crash?  how to avoid collisions among multiple OIIO application instances running simultaneously on the same machine?  how to tune performance?  can it be done without a significant change to the ImageBuf API?  can it be done without severely degrading the performance of images small enough to fit in main memory?

Requirement: C++, strong algorithmic skills

##Shadow mapping

The TextureSystem component of OpenImageIO does great 2D texture sampling and directional environment mapping.  There are API calls that imply that it should be able to do shadow map lookups, but this is currently unimplemented.  It would be great for somebody to make that work so that renderers using OIIO could count on it for shadow mapping.

Requirement: C++, knowledge of computer graphics and shadow mapping techniques

It probably helps if you have a candidate renderer to test it out with, to show that it can make the right pictures with the OIIO shadow lookups.


##Procedural and REST-ful images

An ImageInput doesn't need to read a file -- it can come up with any method it likes to generate the pixels. There are all sorts of handy procedural images that could be useful: ramps, Perlin noise, etc. One wrinkle on this is that we may need to pass information to the ImageInput about such things as resolution requested. We've discussed support for "REST-ful" names like looking up texture from an image named "perlin?res=4096" and the perlin plugin would know how to decode this into a request for a particular maximum resolution.

Requirement: C++, good imagination

##maketx enhancements

"maketx" is our tool to turn image files into tiled, multiresolution texture maps.
There are several maketx projects that would be very helpful:

* Memory efficiency: it would be nice to have maketx able to convert truly huge ("gigapixel") images while keeping a reasonable memory footprint. Currently, it needs to hold at least the top level of the mipmap entirely in memory.
* Conversion of various environment map formats: it would be nice to have modes where a variety of environment map formats (spherical, light probes, etc.) could be converted into either latlong or cube map.

Requirements: C++, some knowledge/interest of texture mapping issues.


##OpenCV integration

OpenCV seems very popular these days.  OpenCV and OIIO have very different goals, neither is a substitute for the other.  But can/should they work better together?  Is it helpful/possible to make an OpenCV plugin that uses OIIO to support all the formats that OIIO is capable of handling?  Or is there some "pipe fitting" code that would make it easier for applications using both OpenCV and OIIO to shuttle the data back and forth?

OK, I'm just making stuff up at this point.  I don't know if there's a useful project here or not.  But perhaps a student who is familiar with both OpenCV and OIIO will see an opportunity for some kind of collaboration or integration and pitch a project that creates a helpful bridge between the two packages.

Requirements: C++, lots of experience with OpenCV.


##OIIO plugins for Firefox or Chrome

This would give CG companies ability to view high-end 'Hollywood' file formats (and correct metadata handling!) in their browsers. It's a bit whimsical, but it might be a good SOC candidate.
Requirements: Experience writing Firefox or Chrome plugins.

##Android port

Sure, why not? I don't know if this is even remotely feasible. But it might be a fun thing to have working.

##Your idea

Go ahead and suggest something else. Also, there's a much more extensive list of smaller and lower-priority tasks that can be found in our ticket system.