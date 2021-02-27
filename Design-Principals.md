### Self contained

`FSG` generated `.svg` should be self contained that all the rendering information should be stored within the document(`.svg`) as possible excepts the specific libraries(`runtime.min.js` and `svg.min.js`) and styles(`runtime.css` and/or your `custom .css`)

### Forward compatibility instead of Backward compatibility 

Since `FSG` is updated so often and the file format isn't not fixed, the attribute names/values may change or even removed. New builder and runtime may not work on old file format. Traditionally, coding for backward compatibility would cause lots of redundant code and increase tons of complexity/bugs to maintain. `FSG` provides the `convert.html` to convert old files to the updated file format instead. Personally, I call this strategy `forward compatibility`. Update the content to the newest file format to make your work to live forever.