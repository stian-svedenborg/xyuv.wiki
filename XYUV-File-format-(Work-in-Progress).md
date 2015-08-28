# The XYUV File Format (Work in Progress)

The core feature of libxyuv is the xyuv file format. It is designed to be a format able to encode almost any raw image format you can imagine. Given the following assumptions:

* The encoded format has at most 4 color components (including alpha).
* Supported color spaces can be converted back to RGB using a 3x3 matrix.
* Sample values are encoded using unorm values.

If you have a raw format, that you would like us to support, but which is not possible to support under these assumptions, feel free to drop me a comment and I'll consider supporting it for a second version of the format.

## Into the Details.

The xyuv file format contains a variable length header and has the following overall structure:

* A .xyuv file consists of one or more frames. Each frame consists of:
  * Frame header
  * One or more plane descriptors
  * Exactly 4 channel-descriptors
  * Raw Image Data

All multi-byte fields in the file format are encoded as BIG endian.

### The Frame Header

    char magic[8];           // Must be: "XYUV_FMT" (no '\0')
    uint32_t checksum;       // Currently reserved, must be 0.
    uint16_t version;        // Version of fileformat, currently 0x0001.
    uint16_t offset_to_data; // Offset from start of frame to start of raw data.
    uint64_t payload_size;   // Size of this frame, size of header + raw data.

    char fourcc[4];          // FOURCC.org code, if any, this field has no semantic meaning.
    uint32_t reserved;       // Reserved, should be zero.
    uint8_t origin;          // Origin of image position of coordinate (0,0), may be either 0 (Upper left) or 1 (Lower left).


    uint32_t width;          // Frame width, for YUV images this is the size in luma samples. (Even if the actual data has no luma channel)
    uint32_t height;         // Frame height. For YUV images, height in luma samples
    uint8_t n_planes;        // Number of separate planes. This decides how many plane descriptors follow.

    // Chroma siting information is primarily present for YUV images and other sub-sampled formats. 
    // It defines how many luma samples are present per chroma sample. e.g. YUV 4:2:0 will have wxh = 2x2.
    uint8_t macro_px_w;      // Width of macro pixel   
    uint8_t macro_px_h;
    float u_x;
    float u_y;
    float v_x;
    float v_y;
    
    io_conversion_matrix conversion_matrix;
