# Brainstorm 🤔 
* Draw over image with semi-transparent color (filter)
* Frame images with another image
* Collage maker
* Place movement logo onto another image in the corner
  

# Proposals 📎 
### Client #1 (A Cause)
Suggest colors that support the cause. Use these colors to make a frame around each image. Then, once framed, add a color filter to the images using another color of the cause. Finally, paste the logo into the bottom right corner of the image. Also add the possibility to put a few words on the image. Possibly add the functionality to change the shape of the image before applying other edits.

### Client #2 (A Family)
Allow different frame types such as:
* Colored frame
* Colored frame slightly transparent
* Standard picture frame
* Shape frame
* Frame made out of another abstract image of the client's choice  

Also add support for overlaying another image such as a family monogram onto the image.

### Client #3 (A Product)
Take an image of the product and allow it to be pasted onto the image in different locations and different sizes. Then, allow text to be put onto the image. Lastly, paste the company logo near the bottom.

### Client #4 (A Developer)
Allow many manipulations such as:
* Ability to swirl image
* Recolor an image
* Put text onto image
* Place image B onto image A
* Many frame options
 * Geometric shapes
 * Colors
 * Images
 * Etc.
* Ability to draw on image (?)
* Collage feature with color and width choices
* Ability to reshape an image into another shape such as a square, circle, or triangle

# Choice 🎉 
I have chosen to go with **Client #1**.

****

# Changelog 📓 

### File "147 Base.py"  
* Imported libraries  
* Added support to get files from working directory  
* Added support for framing images  
**What Works:**  
* Framing images works  
**What Needs Fixed:**  
* Frames are uneven  

### File "147 1.py"  
* Added filter feature  
**What Works:**  
* Makes new copy of each image in folder titled "Filtered Images"  
**What Needs Fixed:**  
* Does not recolor (filter) image  

### File "147 2.py"  
* Renamed "filter" to "tint"  
* New commands are `tint_image(image, r,g,b)` and `tint_all_images(r,g,b)`  
**What Works:**  
* Adds tint of red, green, and blue values specified  
**What Needs Fixed:**  
* Frames are still uneven  

****

# Problems
1. Figuring out how to cover an image with a semi-transparent rectangle. I have been able to paste a semi-transparent rectangle but cannot see the image behind it, only white.


# Solutions
1. Problem solved! 🥇 😄  
**How I fixed it:**
***Changed:***  
```python
def tint_image(image, r,g,b):
    width, height = image.size
    tint = PIL.Image.new('RGBA', (width, height), (0,0,0,0))
    drawing_layer = PIL.ImageDraw.Draw(tint)
    drawing_layer.rectangle([(0,0), image.size], fill=(127,0,127,255))
    result = PIL.Image.new('RGBA', image.size, (r,g,b,90))
    image.paste(result,(0,0))
    print 'Tinting Image...'
    print 'Image',image,'has been tinted.'
    return result
```
***To:***  
```python
def tint_image(image, r,g,b):
    result = PIL.Image.new('RGBA', image.size, (r,g,b,105))
    image.paste(result,(0,0),result)
    print 'Tinting Image...'
    print 'Image',image,'has been tinted.'
    return image
```

****

# That's it!
That's all for today! Tomorrow I plan to even out the frames, add support for pasting logos onto images, and start on a text overlay feature to send memorable messages to supporters. Another idea I had was to add a blur feature to blur out the image some for text-based images. I also want to add support to add multiple effects at once.

_That's all for today!_ (Jan. 31 2017 - 8:22 pm) 👋 🌙 