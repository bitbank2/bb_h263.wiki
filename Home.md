## C++ class
The BB_H263 class is a wrapper over the C functions which comprise the codec. The purpose of the library is to generate RGB565 frames from QuickTime and AVI video files.<br>
This is the entire class definition for BB_H263:<br>

```C
class BB_H263
{
  public:
    BB_H263() {memset(&_h263, 0, sizeof(_h263));}
    int decodeFrame(int x = 0, int y = 0);
    int open(const uint8_t *pData, int iDataSize);
    int open(const char *szFilename, H263_OPEN_CALLBACK *pfnOpen, H263_CLOSE_CALLBACK *pfnClose, H263_READ_CALLBACK *pfnRead, H263_SEEK_CALLBACK *pfnSeek);
#if defined( __LINUX__ ) || defined ( __MACH__ )
    int open(const char *szFilename);
#endif
    int setClipRect(BB_RECT *pRect);
    int getClipRect(BB_RECT *pRect);
    void setFramebuffer(uint8_t *pFramebuffer, int iPitch = -1) { _h263.pFramebuffer = pFramebuffer; _h263.iFramePitch = iPitch;}
    uint8_t *getFramebuffer(void) {return _h263.pFramebuffer;}
    int allocFramebuffer(void);
    void freeFramebuffer(void);
    void close(void);
    int getWidth() {return _h263.iWidth;}
    int getFiletype() {return _h263.u8FileType;}
    int getCurrentFrame() {return _h263.iCurrentFrame;}
    int getHeight() {return _h263.iHeight;}
    int getFrameCount() {return _h263.iFrameTotal;}
    uint32_t getFrameDelay() {return _h263.iFrameDelay;}
    int getLastError() {return _h263.iLastError;}
    void setPixelType(uint8_t u8Type) { _h263.u8PixelType = u8Type;} // defaults to little endian
    uint8_t getPixelType() {return _h263.u8PixelType;}
    
  protected:
    int openInternal(void);
    
  private:
    H263STATE _h263;
}; // class H263
```
**int open()**<br>
There are three versions of the open method - one for video files in memory (RAM & FLASH) and two others for reading videos from files. On Linux/POSIX systems, the filesystem provides APIs for working with remote files, however I added the option to provide your own file callback functions for embedded systems with non-POSIX compliant file systems. The open() method verifies that a file is supported and creates the frame indices and internal buffers needed to allow decoding. A successful call will return a H263_SUCCESS return value. To properly free the memory allocated by bb_h263, a call to close() must be done when you're finished using the video file. This will free all of the internal buffers previously allocated by open().<br>
<br>
**void close()**<br>
Closes the current file (if read from a file) and frees the internal buffers.<br>
<br>
**int allocFramebuffer()**<br>
After successfully opening a video file, it is necessary to allocate or provide a framebuffer to receive the RGB565 frame images. This method uses malloc(). Use the freeFramebuffer() method when finished with the video file.<br>
<br>
**uint8_t * getFramebuffer()**<br>
This method returns a pointer to the start of the current framebuffer. This was either previously provided by you or allocated with allocFramebuffer(). This pointer allows you to access the pixels generated from decoding each video frame..<br>
<br>
**void freeFramebuffer()**<br>
This method frees the framebuffer that was previously allocated using allocFramebuffer(). Do not call this if you provided a framebuffer.<br>
**void setFramebuffer(uint8_t *pFramebuffer, int iPitch)**<br>
This method allows you to pass a framebuffer pointer for use by bb_h263. The pitch value specifies the number of bytes per line for the video. For example, if displaying a small video in the middle of a Linux framebuffer, you would specify the byte width of the display.<br>
<br>
**int setClipRect(BB_RECT *pRect)**<br>
Sets a clipping rectangle for drawing the output frames. This allows you to encode videos of sizes which do not conform to the H.263 standard (e.g. 320x240) and not have to manage the unused areas. The clip rectangle must be defined on macroblock (16x16) pixel boundaries. If given coordinates which do not fall on 16-pixel boundaries, they will be "snapped" to the nearest.<br>
<br>
**int getClipRect(BB_RECT *pRect)**<br>
After setting a clipping rectangle, possibly on unsupported boundaries, this function returns the actual clip rectangle used to draw the output.<br>
<br>
**int getWidth()**<br>
Returns the width of the current video in pixels.<br>
<br>
**int getHeight()**<br>
Returns the height of the current video in pixels.<br>
<br>
**int getCurrentFrame()**<br>
Returns the current frame (before decoding). The first frame is 0.<br>
<br>
**int getFiletype()**<br>
Returns the video file type (Quicktime or AVI) as H263_FILE_AVI or H263_FILE_QT.<br>
<br>
**int getFrameCount()**<br>
Returns the total number of video frames in the current file.<br>
<br>
**int getFrameDelay()**<br>
Returns the frame delay (video framerate) in microseconds per frame.<br>
<br>
**int getLastError()**<br>
Returns the last error from the last operation.<br>
**void setPixelType(uint8_t u8Type)**<br>
Sets the output pixel type to either of H263_PIXEL_RGB565_LE (little-endian) or H263_PIXEL_RGB565_BE (big-endian).<br>
<br>
**uint8_t getPixelType()**<br>
Returns the pixel type previously set with setPixelType(). The default value is H263_PIXEL_RGB565_LE.<br>
<br>
**int decodeFrame(int x, int y)**<br>
Decodes the current frame at the given offset in the framebuffer. This allows for use-cases where you're decoding a small video to a Linux framebuffer. The x/y values specify the upper left corner of where the video frame is drawn into the larger framebuffer. After successfully decoding a frame, the internal counter (getCurrentFrame) will be incremented. When the last frame is reached, this function will return H263_VIDEO_ENDED (successful last frame). It will then reset the current frame to 0 to allow for continous playback.<br>

