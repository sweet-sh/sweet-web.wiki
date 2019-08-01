When the post is made:
The check for emptiness still stands, actually. Either send the HTML to the server and parse it for the non-text elements or suck it up and send the quill delta and turn that to html and also the image, embed, and link preview arrays. I think just use the delta.

Block pasting and dropping images into community rules and description forms

Server-side:
Maybe change that regex to take t= into account?