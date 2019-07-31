New and improved front end editor rough spec:
* Register the following embed types with Quill: link preview, video embed preview, image, spacer. All 100px high.
* All embeds will be shown in the editor with a moving handle and an (x) just like the images below the editor currently have.
* Link preview embeds' values will just be the url of the link. Upon their creation, they'll send a request to the server for the other stuff, which will be filled in upon response. They should have ids like link-preview-1, link-preview-2, etc, maintained even while they're floating, so that they can be found when the server responds with this information to put it in. This will have to be re-done when the post is made; all the server will read from the uploaded post is the url. Tag: a, classname: link-preview i guess.
* Images won't have values; the urls will have to be attributes, starting out with the placeholder value of "uploading..." I guess. Same id scheme as link preview's, so that they can be found for the progress bar and the thumbnail update to be potentially done as the upload request proceeds. Tag name: img, class-name: new-post-image, i guess.
* Video embeds will have the value of their urls. When creating a video embed, the url will have to be validated as either a youtube or a vimeo url. The video embed preview will be created just like the link preview preview when displayed in the editor.
* So, I guess we'll need a special server api function for getting link preview information. Can we set a strict cross-origin policy for it to stop it from being used by random other sites somehow someday? (Same with image uploading, actually, now that I think about it)
* Spacers will just be dotted line things. No attributes, no values. Div with classname fun-spacer.
* When user clicks add an image, a file input somewhere will be clicked. When that file input changes, its value will be checked for type and a new-post-image will be created at the cursor or where the cursor most recently was if not in focus. A file reader for the image and an XHR for the upload will be created with instructions to modify that new-post-image. Or maybe they'll re-find it from its id? And let's say that this is all in a function accessible at ql-container.addImage(), which is called with the fileList when the addImage button is clicked and, actually, when the copy and paste or drag and drop events happen to it.
* When the link preview or video embed buttons are clicked, a textarea will have to appear asking for the url with a little "add" button. When the add button is clicked, the url is validated and the embed is created with the value of the url and ...loading... in all the places where text should be and a spinner for the image. Then, ask the server for the details and put them in place for the thing with that ID when they get here. I guess ql-container.addLink() and addVideo().
* Everything gets placed at the cursor with the native Quill API.

Re-ordering:
When the move handle is activated, add a spacer after it and make that element float over its current position, which will take it's place. As the cursor moves, move the element the same amount, as long as it doesn't go above the top or below the bottom of the editor. If its top line goes above the middle of the element (<p> or quill embed thing) above it, switch the spacer with that element. If its bottom line goes below the middle of the element below it, switch the spacer with that element. If there's none of those elements above or below it, that cannot happen. When movement ends, put the moved thing where the spacer is in the DOM. God, how does this part sound relatively simple.
This assumes that no element will be moved more than one element up within one move event... unless we want to compare its new position to each element above it, and above that, and above that, until we find one that's below/above it depending on which direction we're moving in. Actually, that does kind of make sense.

When the post is made:
The check for emptiness still stands, actually. Either send the HTML to the server and parse it for the non-text elements or suck it up and send the quill delta and turn that to html and also the image, embed, and link preview arrays.

Server-side:
Maybe change that regex to take t= into account?

HTML for link previews with the x and arrow:
```
<a class="link-preview-container{{#eq embed.type "video"}} embedded-video-preview{{/eq}}" target="_blank" rel="noopener noreferrer" embedurl="{{embed.embedUrl}}" href="{{embed.linkUrl}}">
    <div style="display:flex;justify-content:center;position:relative;">
        <img class="link-preview-image {{#eq embed.type "video"}}embedded-video-preview-image{{/eq}}" src="/images/spinner.gif" />
        {{#eq embed.type "video"}}
            <i class="fas fa-play-circle link-preview-icon" style="color: white;filter: drop-shadow(0 0 2px rgba(0,0,0,0.5));position: absolute;font-size: 30px;align-self: center;"></i>
        {{/eq}}
    </div>
    <div class="link-preview-text-container">
        <span class="link-preview-title">...loading...</span>
        <span class="link-preview-description">...loading...</span>
        <span class="link-preview-domain">...loading...</span>
    </div>
<div class="preview-controls">
    <a href="javascript:void(0)" class="image-control image-clear" title="Clear"><i class="fas fa-times"></i></a>
    <a href="javascript:void(0)" class="image-control image-move" title="Move" ondragstart="return false;" ondrop="return false;"><i class="fas fa-arrows-alt"></i></a>
  </div>
</a>
```
something like that. Fill in the "...loading..."s and the image after the request to sweet for that information completes.

todo: fix the weird url input box aura clipping thing, some people give us weirdly proportioned images, like those jQuery motherfuckers

rearranging breakdown:
attach listener for touchstart and mousedown to the move handle when the preview is created
both call prepareImageForMoving, which seem to work
the main assumption that seems to need to be corrected in moveimagecont is that all of the elements will be the same height. will need to get the height and position of the before if moving up and the after if moving down
otherwise, the basic event sequence seems to hold up
test what happens if an upload fails or a link preview is declared invalid and the element is removed while it's floating. or. just trigger a mouseup and a touchend if there's an error, i guess, i think it can just be done on document? actually, we'll see