* Entities - replace some symbols

Example: 
    &lt; - less than
    &gt; - greater than
    &amp; - ampersand
    &quot; - double quote
    &apos; - single quote
    &nbsp; - non-breaking space
    &copy; - copyright
    &reg; - registered


-------------------
* ImageMap - ImageMap used to link multiple URLs to an image.

    <map name="workmap">
    <area shape="rect" coords="0,0,82,126" href="sun.htm" alt="Sun">
    <area shape="circle" coords="90,58,3" href="mercury.htm" alt="Mercury">
    <area shape="circle" coords="124,58,8" href="venus.htm" alt="Venus">
    </map>


* marquee - used to display scrolling text
    <marquee behavior="scroll" direction="left">
        This is a scrolling text.
    </marquee>
    

---------------------

* <figure>
- Wraps media like images, charts, or code with a caption.
- Use when the image needs a caption.

<figure>
  <img src="cat.jpg" alt="Cat">
  <figcaption>A cute cat.</figcaption>
</figure>


-----------------------

* Inline Element --- only the width it needs and stays on the same line.

-----------------

* Block Element --- Takes the full width and starts on a new line. 

-----------------

* <em> 
    - Adds semantic emphasis (importance). Usually displayed in italics.
    - Meaningful for screen readers.
    - Usually italic by default.

-----------------

* <i> 
    - Displays text in italic style without adding emphasis. 