# Supporting Your Own Formats

libxyuv ships with support for a number of YUV formats. My goal is to support every non-compressed format listed at [fourcc.org](http://www.fourcc.org) (If anyone have any reference images they would like to share with me for that purpose, I would be much obliged). You may find that one of these fit your need. I will try to document each format supported here in due course.

You may, however, also use xyuv to support your own formats, or simply formats that are not listed at fourcc. There are a few ways to do that, but the easiest by far is to create a format template (and possibly chroma siting and conversion matrix templates as well).

## The Basics

The first thing you need to know is that libxyuv is completely data-driven. What I mean by this is that you don't have to write any code to support a new raw pixel format. All you need to do is to create a text file called a _format template_ and xyuv will do the dirty work for you.

### Planes, Blocks and Block Reordering

The basic entities of a raw format are planes and blocks. A **plane** can be viewed as a separate image which only encodes part of the colour information in your data. Most images have only one plane, but some have 2, 3 or even 4 planes. The xyuv file format supports up to 255 planes, but I wouldn't advise using all of them ;).

> An example: The YUV format IMC1 has all Y samples stored first in memory, followed by all U samples and finally all V samples. Hence this is a three plane format.

Once you have a concept of how many planes your image has, then you need to determine layout of your **blocks**.

In xyuv, each plane is divided into blocks. A **block** is a block of continuous bits which group together one or more pixels. Say for instance that you have an image in the [UYVY](http://www.fourcc.org/yuv.php#UYVY) YUV format. This is a single plane 4:2:2-subsampled yuv image as shown below.

**TODO: Link image.**

Each pair of 2 pixels is encoded as 32 bits (notice the little endian encoding), with V coming as the first byte, then Y1, then U, and finally Y0. This means that for this format, you will have one plane and a **block stride** of 32 bits.

Furthermore notice that each channel has a different number of pixels encoded in this block. The Y channel has 2 pixels which map back to the original image as a 2x1 block of pixels. Whilst the U and V channels have only 1 pixel each. This mapping between the plane block and the "normal" image is specified in the **channel block** specified [below](#y_block-u_block-v_block-and-a_block). 


#### Advanced use of blocks

If you have both blocks and multiple planes things become a little more abstract: In xyuv the concept of **channel blocks** are shared across all planes. That is, if you have specified a **channel block** size of 2x2 for the Y channel, you may read one of the four samples from plane 0, then two from plane 1 and finally the last one from plane 2. In the extreme case you may even split a single pixel into it's individual bits and scatter these around as you please.

The key limitation is that the plane's **block stride** and your **channel blocks** are intimately linked. As XYUV advances to the next channel block in your image, it will also advance to the next block in each of the planes. This means that you must fit all the bits from all the pixels in a **channel block** inside the **plane blocks**. You may not cross a plane block boundary.

XYUV also supports reordering the plane blocks after encoding to create a more cache efficient layout. See [here](#advanced-supporting-reorderings-of-plane-blocks) for more information. 

### Sub-Sampling

Sub-sampling is a concept introduced by the YUV colour space. YUV (or more correctly YCrCb) splits the colour channels into three parts Y with is the luma (light) information and two chroma channels U/V (Cr/Cb). The reason for this stems back to the dawn of colour TV, but lets not go there.

What is important for this section is that research has shown that the human eye is much more perceptive to changes in luminance (i.e. black-white) than to changes in chroma (colour). Engineers have taken advantage of this to create image formats with more luma information than chroma. They have done this using something called chroma sub-sampling.     

The literature commonly expresses chroma sub-sampling through a number triplet like 4:4:4, 4:2:2, 4:2:0, 4:1:1 or 4:1:0. After looking at them for months on end I have yet to figure out a consistent way to think about them (no, the Wikipedia page is not much help either). So in the end I have completely scrapped the concept and will use a different notation in this library.

This brings us to why this matters to you: XYUV expresses sub-sampling through something called macro-pixel. It means that we take a pair of U and V samples and group them together with all the corresponding luma samples.
In short this means that a subsampling mode is expressed with two integers, macro_px_w and macro_px_h. This specifies the layout of the luma samples that map to a single U/V pair.

## Advanced: Supporting Reorderings of Plane Blocks.

In some use cases it is beneficial to reorder the location of pixels in memory to something that is not linear. One example is textures used in 3D rendering, reordering the pixels will usually improve cache hit rates and help increase performance.

XYUV supports reordering of pixels like this, under the following constraints:

* Reorderings must be specified per **plane block**. 
* Reorderings are specified per plane. (You may reorder plane 0 but not plane 1 for instance).
* When calculating the line-stride of a plane, the image_w/image_h variables are padded to be aligned to a multiple of the mega_block_w/mega_block_h.

To give an example, below is a block order descriptor for an RGBA8888 format swizzled using DirextX 12's [standard swizzle](https://msdn.microsoft.com/en-us/library/windows/desktop/dn770442(v=vs.85).aspx). 

```
"planes" : [
        {
            "base_offset"  : "0",
            "line_stride"  : "image_w*32/8",
            "plane_size"   : "line_stride*image_h",
            "block_stride" : 32,
            "interleave_pattern" : "NO_INTERLEAVING",
            "block_order" : {
                "mega_block_width"  : 128,
                "mega_block_height" : 128,
                "x_mask" : [   6, "-",   5, "-",     4, "-",   3, "-",     2, "-", "-", "-",      1,   0 ],
                "y_mask" : [ "-",   6, "-",   5,   "-",   4, "-",   3,   "-",   2,   1,   0,    "-", "-" ]
            }
        }
    ]
```

You will notice that the pattern given is slightly different than that of MSDN, this is because we specify the pattern per plane block, and not per byte as MSDN does.

So how does this work, let us look at an arbitrary block which is the **x**'th block on the **y**'th line of blocks in the plane.

First the bits from x (x_bits) are calculated using **x** and the **x_mask** as follows. Parsing x_mask from left to right: The most significant bit in the result is bit 6 from **x** then comes a zero, then bit 5 from **x** then zero, bit 4, zero, bit 3, zero, bit 2, zero, zero, zero, bit 1 and bit 0. 

Likewise the bits from y (y_bits) are calculated to be:
 zero,  bit 6 from **y**, zero,  bit 5, zero, bit 4, zero, bit 3, zero, bit 2, bit 1, bit 0, zero, zero.

Finally the block offset is calculated as:
offset = x_bits ^ y_bits; (x_bits XOR y_bits).

Offset is now measured in plane blocks, so the actual new position of the block will be:
new_x = offset % mega_block_width
new_y = offset / mega_block_width

Bit patterns must be constructed in such a way that all 0 <= **x** < mega_block_width and 0 <= **y** < mega_block_height results in an offset value that is < mega_block_width * mega_block_height.
 
## Defining Your Format 

Now that we have the basics covered we need to define the actual pixel format file. The file is a regular text file, specified in what I like to call "JSON with line comments". i.e. You specify the format in JSON, but any line starting with a hash (#) will be ignored.

### Relevant JSON syntax

JSON definitions looks very much like Python definitions of the similar constructs.

#### types

A string is started and ended with double quotes:
    
    "a string"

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

## Format Template Structure

The root of a format template file is a dictionary that has a number of optional and mandatory fields.

The mandatory fields are:

* [origin](#origin)
* [subsampling_mode](#subsampling_mode)
* [planes](#planes)
* [y_block](#y_block-u_block-v_block-and-a_block)
* [u_block](#y_block-u_block-v_block-and-a_block)
* [v_block](#y_block-u_block-v_block-and-a_block)
* [a_block](#y_block-u_block-v_block-and-a_block)

The optional fields are:

* [fourcc](#fourcc)

At the end of this page you will find a fully documented [example](#example-format-template).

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

The planes field is an array of dictionaries describing a plane:

     "planes" : [
         {
             "base_offset"  : <minicalc>,
             "line_stride"  : <minicalc>,
             "plane_size"   : <minicalc>,
             "block_stride" : <int>,
             "interleave_pattern" : <"NO_INTERLEAVING"|"INTERLEAVE_0_2_4__1_3_5"|"INTERLEAVE_1_3_5__0_2_4">,
             "block_order" : {
                "mega_block_width"  : <int>,
                "mega_block_height" : <int>,
                "x_mask" : [ <int|"-">, ... ],
                "y_mask" : [ <int|"-">, ... ]
            }
         },
         {...}
     ]

The fields of each plane-dictionary are:

* `base_offset`: Offset into the raw data to the first byte that is part of the image. Measured in bytes.
* `line_stride`: Stride in bytes from one line of pixels/block to the next. The line stride is always positive, even for images where origin is lower_left.
* `plane_size`: Size in bytes of this plane.
* `block_stride`: Size in **bits** of one block in this plane.
* `interleave_pattern`: **Optional** Interleave mode of the plane. Value may be one of:
   * NO_INTERLEAVING: Lines are linear, line 0 before line 1 before line 2 etc. This is the default.
   * INTERLEAVE_0_2_4__1_3_5: Line 0 then 2 then 4 ... then 1 then 3 then 5 ...
   * INTERLEAVE_1_3_5__0_2_4: Line 1 then 3 then 5 ... then 0 then 2 then 4 ...  
* `block_order`: **Optional** Describing the reordering of the blocks in the plane, to be performed after encoding and before decoding.
    * `mega_block_w` : Width of mega-block in **plane blocks** (default: 1).
    * `mega_block_h` : Height of mega-block in **plane blocks** (default: 1).
    * `x_mask` : Array describing a swizzling of bits from the x-coordinate of the block. See [here](#advanced-supporting-reorderings-of-plane-blocks) for more information. "-" means that this target bit is always zero.
    * `y_mask` : Array describing a swizzling of bits from the y-coordinate of the block. See [here](#advanced-supporting-reorderings-of-plane-blocks) for more information. "-" means that this target bit is always zero.

`<minicalc>` values are strings that are interpreted using an internal tool in libxyuv. For a complete definition of the available syntax, please refer to the wiki page on [Minicalc](https://github.com/stian-svedenborg/xyuv/wiki/Minicalc-Reference). An important note is that there are certain variables that are defined for the interpreter at various stages in the parsing of these fields:

* Whilst interpreting "line_stride" the variable `base_offset` is available and set to the base offset of the current plane.
* Whilst interpreting "plane_size" the variables `base_offset` and `line_stride` corresponding values of the current plane.
* Whilst interpreting any minicalc field of subsequent planes, the base offset, line stride and plane size of the previous planes are made available under the variables `plane[N].base_offset`, `plane[N].line_stride` and `plane[N].plane_size` where N is an integer strictly less than the index of the current plane.
* In addition the following variables are available for all minicalc expressions in this field: `image_w`, `image_h`, `macro_px_w` and `macro_px_h`.

### y_block, u_block, v_block and a_block

These fields are all **MANDATORY**.

The next piece of the format template is the channel descriptors named `y_block`, `u_block`, `v_block` and `a_block`. These all have the following structure, here illustrated by the `a_block`:

    "a_block" : {
        "block_w" : <int>,
        "block_h" : <int>,
        "samples" : [ <sample_descriptor>, ... ]
    }

The fields are:
* `block_w`: The width of the block measured in this channel's samples (i.e. in the example over it is the width in alpha samples).
* `block_h`: The height of the block measured in this channel's samples.
* `samples`: A list of sample descriptors. The list must contain exactly `block_w` * `block_h` samples with sample.has_continuation == false. i.e. Every sample must be described.

When describing a format which lacks one or more channels, simply declare that the width and height are both 0 and an empty sample array.

    "a_block" : {
        "block_w" : 0,
        "block_h" : 0,
        "samples" : []
    }

### Sample descriptor

This descriptor is part of the channel block fields (`y_block`, `u_block`, `v_block` and `a_block`) and describe the location of the bits for a single sample (colour component value). 

It is a requirement that all the bits in all samples must be within the same block, but may come from different planes. i.e. You cannot overflow the block stride listed in the plane descriptors.

It has the following layout:

    {
        "plane" : <int>,
        "int_bits" : <int>,
        "frac_bits" : <int>,
        "offset" : <int>,
        "has_continuation" : <bool>  # OPTIONAL 
    }
    
The fields are:

* `plane`: The plane this sample should be read from. 0-indexed.
* `int_bits`: The number of integer bits in this sample. See definition of unorm values.
* `frac_bits`: The number of fractional bits in this sample. See definition of unorm values.
* `offset`: Offset from the least significant bit of the block to the least significant bit of this sample.
* `has_continuation`: If true then this sample will be concatenated with the next. See section on continuation blocks below. If not present it will be set to false.

#### Restrictions on Samples

Sample descriptors are subject to the following constraints:
* No two samples may overlap.
* For continuation samples, all integer bits must be specified before any fractional bits. i.e. If a sample in a continuation sample chain reads a fractional bit, then no further integer bits may be read.

**NB! Formats breaking any of these constraints will be rejected as invalid.**

#### Continuation Samples

XYUV supports splitting up samples in the same block, even across planes. What this means is that if you have an unorm 8.8 value, you can split it into as many pieces as you would like and spread those pieces around the block or even across planes.

> An example:
> Say we have an unorm 8.8 sample that we wish to store in a fancy manner. Let us take the 4 most significant integer bits and place on plane 0 and then place the remaining bits on plane 1. We would do this as follows:

    "samples" : [
        {
            "plane" : 0,
            "int_bits" : 4,
            "frac_bits" : 0,
            "offset" : 0,
            "has_continuation" : true 
        },
        {
            "plane" : 1,
            "int_bits" : 4,
            "frac_bits" : 8,
            "offset" : 0,
            "has_continuation" : false 
        },
        # ... Remaining samples
    ]
 
> These bits would now be concatenated before conversion takes place (or in the case of writing, split).

You are allowed to split your samples any way you want, but make sure that none of the bits overlap.

# Example Format Template

Below is an example of one of the format templates that ship with the library, more examples can be found [here](https://github.com/stian-svedenborg/xyuv/tree/master/formats).

The [IMC1](https://msdn.microsoft.com/en-us/library/windows/desktop/dd206750(v=vs.85).aspx#imc1) format is a three plane YVU format (the V plane comes before the U plane), which has the 4:2:0 subsampling mode (2x2 in our notation).

    ##########################################
    #                 IMC1                   #
    ##########################################
    {
        # The fourcc value is IMC1
        "fourcc" : "IMC1",
      
        # Pixel (0,0) is in the upper left corner of the image.
        "origin" : "upper_left",
     
        # Chroma subsampling mode is 4:2:0, corresponding to a 2x2 macro pixel.
        "subsampling_mode" : {
            "macro_px_w" : 2,
            "macro_px_h" : 2
        },
    
        # Three planes, Y before V before U.
        "planes" : [
            # Luma plane (Y)
            {
                # Start at the beginning
                "base_offset"  : "0",
                
                # Ensure that we always allocate full blocks. This is the right way to do it unless you
                # are using a format with restrictions on image size.
                "line_stride"  : "next_multiple(image_w, macro_px_w)",
                
                # Make sure each plane is also large enough to hold each macro pixel.
                "plane_size"   : "line_stride * next_multiple(image_h, macro_px_h)",

                # Even though the macro pixel is 2x2 each sample in the luma plane is ordered linearly.  
                # Therefore the block_stride is 8 bits.
                "block_stride" : 8,

                # The plane is not interleaved.
                "interleave_pattern" : "NO_INTERLEAVING"
            },
            {
                # The V plane must start at a line that is a multiple of 16. [MSDN]
                "base_offset"  : "next_multiple(image_h, 16) * plane[0].line_stride",
                
                # The line stride must be the same as for plane 0.
                "line_stride"  : "plane[0].line_stride",
                
                # The size of plane 1 is smaller than that of plane 0 as we are using 2x2 sub-sampling. 
                "plane_size"   : "line_stride * next_multiple(image_h, macro_px_h)/macro_px_h",

                # Samples in the chroma planes are also linear.
                "block_stride" : 8,

                # No interleaving
                "interleave_pattern" : "NO_INTERLEAVING"
            },
            {
                # The U plane must start at a line that is a multiple of 16. [MSDN]
                "base_offset"  : "next_multiple(plane[1].base_offset + plane[1].size, 16 * plane[0].line_stride )",
                
                # Much the same as for the V plane
                "line_stride"  : "plane[0].line_stride",
                "plane_size"   : "line_stride * next_multiple(image_h, macro_px_h)/macro_px_h",
                "block_stride" : 8,
                "interleave_pattern" : "NO_INTERLEAVING"
            }
        ],
     
        # Channel descriptor for the luma channel
        "y_block" : {
            # This is where we specify that the luma plane is linear.
            "block_w" : 1,
            "block_h" : 1,
            "samples" : [
                {
                    # From which plane is this sample read from.
                    "plane" : 0,
                        
                    # Bits used in the integer part of the format. 
                    "int_bits" : 8,
    
                    # Bits used in the fractional part of the format.
                    "frac_bits" : 0,
                        
                    # Offset from the least significant bit to this sample.
                    "offset" : 0
                }
            ]
        },
    
        "u_block" : {
            "block_w" : 1,
            "block_h" : 1,
            "samples" : [
                {
                    # From which plane is this sample read from.
                    "plane" : 2,
    
                    # Bits used in the integer part of the format.
                    "int_bits" : 8,
    
                    # Bits used in the fractional part of the format.
                    "frac_bits" : 0,
    
                    # Offset from the least significant bit to this sample.
                    "offset" : 0
                }
            ]
        },
    
        "v_block" : {
            "block_w" : 1,
            "block_h" : 1,
            "samples" : [
                {
                    # From which plane is this sample read from.
                    "plane" : 1,
    
                    # Bits used in the integer part of the format.
                    "int_bits" : 8,
    
                    # Bits used in the fractional part of the format.
                    "frac_bits" : 0,
    
                    # Offset from the least significant bit to this sample.
                    "offset" : 0
                }
            ]
        },
    
        # There are no alpha samples in this image.
        "a_block" : {
            "block_w" : 0,
            "block_h" : 0,
            "samples" : []
        }
    }