# Supporting Your Own Formats

libxyuv ships with support for a number of YUV formats. My goal is to support every non-compressed format listed at [fourcc.org](http://www.fourcc.org) (If anyone have any reference images they would like to share with me for that purpose, I would be much obliged). You may find that one of these fit your need. I will try to document each format supported here in due course.

You may, however, also use xyuv to support your own formats, or simply formats that are not listed at fourcc. There are a few ways to do that, but the easiest by far is to create a format template (and possibly chroma siting and conversion matrix templates as well).

## The Basics

The first thing you need to know is that libxyuv is completely data-driven. What I mean by this is that you don't have to write any code to support a new raw pixel format. All you need to do is to create a text file called a _format template_ and xyuv will do the dirty work for you.

### Planes and Blocks

The basic entities of a raw format are planes and blocks. A **plane** can be viewed as a separate image which only encodes part of the colour information in your data. Most images have only one plane, but some have 2, 3 or even 4 planes. The xyuv file format supports up to 255 planes, but I wouldn't advise using all of them ;).

> An example: The YUV format IMC1 have all Y samples stored first in memory, followed by all U samples and finally all V samples. Hence this is a three plane format.

Once you have a concept of how many planes your image have you need to determine the **block** layout.

In xyuv, each plane is divided into blocks. A **block** is a block of continuous bits which group together one or more pixels. Say for instance that you have a format like the one illustrated below: You divide your image into squares of 4x4 pixels. In memory, the pixels of one square is written before the pixels of the next. Such an image would have a block grouping together 16 pixels in a _block_.

#### Advanced use of blocks

If you have both blocks and multiple planes things become a little more abstract: In xyuv the concept of blocks are shared across all planes. What I mean by this is that if you have 3 planes and have decided on a 4x4 block size, then all your planes would have 4x4 blocks. However, this does not mean that you have to store 16 samples on each plane...

To be slightly more clear let us look at IMC1 again. IMC1 is a 4:2:0 subsampled YUV image format. This means that the image is split into blocks of 2x2 pixels. This pixel-block consists of 4 Y samples, 1 U sample and 1 V sample. Each sample is 8 bits wide and the samples are split across 3 planes.

The first plane has all the Y samples, in such a way that block 0 comes before block 1 which comes before block 2 etc. in memory. Within each block the top row of Y samples are written before the bottom row. Thus in plane 0 (Y-plane) each block consists of 4 8-bit samples. The stride from one block to the next is thus 32 bits.

The second and third plane are a bit different though. Here you only have one sample per block, so the layout is completely linear. Sample 0 comes before sample 1 which is before sample 2 etc... The stride from one block to the next is likewise only 8 bits.

The lesson to learn is that a block is simultaneously two things, it is a macroscopic split of the pixels in an image, but it is also the layout of those pixels across the different planes in the raw data.   

### Sub-Sampling

Sub-sampling is a concept introduced by the YUV colour space. YUV (or more correctly YCrCb) splits the colour channels into three parts Y with is the luma (light) information and two chroma channels U/V (Cr/Cb). The reason for this stems back to the dawn of colour TV, but lets not go there.

What is important for this section is that research has shown that the human eye is much more perceptive to changes in luminance (i.e. black-white) than to changes in chroma (colour). Engineers have taken advantage of this to create image formats with more luma information than chroma. They have done this using something called chroma sub-sampling.     

The literature commonly expresses chroma sub-sampling through a number triplet like 4:4:4, 4:2:2, 4:2:0, 4:1:1 or 4:1:0. After looking at them for months on end I have yet to figure out a consistent way to think about them (no, the Wikipedia page is not much help either). So in the end I have completely scrapped the concept and will introduce a separate notation in this library.

This brings to why this matters to you: XYUV expresses sub-sampling through something called macro-pixel. It means that we take a pair of U and V samples and group them together with all the corresponding luma samples.
In short this means that a subsampling mode is expressed with two integers, macro_px_w and macro_px_h. This specifies the layout of the luma samples that map to a single U/V pair.
 

## Defining Your Format 

Now that we have the basics covered we need to define the actual pixel format file. The file is a regular text file, specified in what I like to call "JSON with line comments". i.e. You specify the format in JSON, but any line starting with a hash (#) will be ignored.

### Relevant JSON syntax

JSON definitions looks very much like Python definitions of the similar constructs.

#### types

A string is started and ended with single or double quotes:
    
    "a string"
    'another string'
    """ a fancy string
     which may even have line breaks"""

Integers are written as regular numbers
    
    23
    -5

Floating point numbers can be written as integers, scientific notation or with a . (dot).
    
    3.14
    6
    4.2e1

#### dictionaries 

Dictionaries are contained in curly brackets and key : value pairs are separated by commas.

    {
       key : value,
       key : value
    }

#### arrays

Arrays are contained in square brackets and values are separated by commas.

    [ 1, 2, 3, 4, 5 ]
    [ { "a" : 1 }, {"b" : 2} ]

### subsampling_mode
This field is **MANDATORY**.

The _subsampling_mode_ field is a dictionary object consisting of two key-value pairs:

    "subsampling_mode" : {
        "macro_px_w" : <int>,
        "macro_px_h" : <int>
    }

If you are writing an RGB image format, simply set both values to 1.

### origin 
This field is **MANDATORY**.

The _origin_ field is a single string which may have one of the following values.

    "origin" : <"upper_left"|"lower_left">

It can have the following values:

* "upper_left" - Coordinate (0,0) is in the upper left hand corner of the image.
* "lower_left" - Coordinate (0,0) is in the lower left hand corner of the image. 


If the image is upper left it means that the first line of data in your raw buffer corresponds to the top row of pixels/blocks in your image.

### planes
This field is **MANDATORY**.

The planes field is an array of dictionaries describing a plane. The fields of each plane-dictionary are:

     "planes" : [
         {
             "base_offset"  : <minicalc>,
             "line_stride"  : <minicalc>,
             "plane_size"   : <minicalc>,
             "block_stride" : <int>,
             "interleave_pattern" : <"NO_INTERLEAVING"|"INTERLEAVE_0_2_4__1_3_5"|"INTERLEAVE_1_3_5__0_2_4">
         },
         {...}
     ]

* `base_offset`: Offset into the raw data to the first byte that is part of the image. Measured in bytes.
* `line_stride`: Stride in bytes from one line of pixels/block to the next. The line stride is always positive, even for images where origin is lower_left.
* `plane_size`: Size in bytes of this plane.
* `block_stride`: Size in **bits** of one block in this plane.
* `interleave_pattern`: Interleave mode of the plane. Value may be one of:
   * NO_INTERLEAVING: Lines are linear, line 0 before line 1 before line 2 etc.
   * INTERLEAVE_0_2_4__1_3_5: Line 0 then 2 then 4 ... then 1 then 3 then 5 ...
   * INTERLEAVE_1_3_5__0_2_4: Line 1 then 3 then 5 ... then 0 then 2 then 4 ...  

`<minicalc>` values are strings that are interpreted using an internal tool in libxyuv. For a complete definition of the available syntax, please refer to the wiki page on [Minicalc](https://github.com/stian-svedenborg/xyuv/wiki/Minicalc-Reference). An important note is that there are certain variables that are defined for the interpreter at various stages in the parsing of these fields:

* Whilst interpreting "line_stride" the variable `base_offset` is available and set to the base offset of the current plane.
* Whilst interpreting "plane_size" the variables `base_offset` and `line_stride` corresponding values of the current plane.
* Whilst interpreting any minicalc field of subsequent planes, the base offset, line stride and plane size of the previous planes are made available under the variables `plane[N].base_offset`, `plane[N].line_stride` and `plane[N].plane_size` where N is an integer strictly less than the index of the current plane.
* In addition the following variables are available for all minicalc expressions in this field: `image_w`, `image_h`, `macro_px_w` and `macro_px_h`.