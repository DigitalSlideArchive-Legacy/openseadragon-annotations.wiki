Some high level comments:

Annotation=A text/tag that applies to the entire image or an ROI
Markup-- Think marker, this is the actual drawing/object/shape


Supported Shape Primitives in OSD Annotation:

Generic Properties EACH object must have:
    Name, date, flavor, color,shape,whatever,whatever <list if optional>


Point:
    Properties:  
Circle:

Rectangle:

Polygon:

Polyline:


Need to think of how to structure the actual object/JSON, likely want to nest/group things so for a given markup, this would be represented as a 

List of Dictionaries:



So we return an array, each element of the array is a dictionary, and the dictionary then has the following absic structure:

    Ref_Image_Info:  { 'WhatImageDidyouDrawOn', ImageId,whatever  } 
    System_Info:  { Server Address that you were using, annotationFlavor  (Openseadragon-annotations version 1.1??), what brower person was using, what OS, etc, etc...} 
    SessionInfo:   AnnotationRevisionID (If we ever edit/update an existing annotation),  WhoCreatedIT(OrigUserID), WhoEdited/UpdatedIt (Does this apply at the session or at the shape level?? ),  TimeOrigCreation,  UpdateTiem


   ImageAnnotation;  This is ROI independent, applies to the ENTIRE image--  Was it black, was it white, crappy image, looks weird, has PHI, whatever


   Object Level Properties:
              Shape -->  Coordinates, color, zoom_when_drawn, fill color, InvalidShape <ServerSide Processed???>
              Label -->  Two types of labels, one is essentially the INDEX of the object which we need to refer to for convenience (this is the ith element in the array)
                  Second is the actual words to describe it...
                       ONC Ewe have the words, this also needs  ADDITIONLA info, for example, "FREETEXT",  "WordList", Ontology, blah blah blah
 (What's an invalid shape-- it's very easy to create a polyline that actually does not end where it started, need to not DELETE this shape, but should know it is goofy, same with a polyline )


                
          




TO BE DEtERMINED:  Do we also store the ImageID within EACH Object in case I ever mix/match shapes, there's defintiely use cases where I would want to extract only a single "shape" from a annotation session


Commands of interest:

Annotationstate.storeAnnotations()

### This returns a list of dictionaries, each dictionary is a markup object that consists of all the necessary metadata and properties;  the only ones that are critical are   type:  Which is circle, rect, polygon, polyline ,and the list of points 

Points are stored as a LIST of dictionaries of x,y [ { x: #, y: # }, {x:#, y:#} ]
The only confusing thing here is that the X/y values are stored in OSD convention, which is basically a number scaled ot the maximum X dimension...

annotationState.clearAnnotations() removes the currently loaded "stuff"

finally, annotationState.loadAnnotations()  will take an array of objects as described above.  Of note, you can actually create your own annotations from scratch as long as you follow the proper formula, which is quite basic, at least to start


So to create a rectangle that is in the upper corner of the document, you would do

myrect = {  type: 'rect', points: [ {x:0.25,y:0.25}, {x:0.35,y:0.35} ], color:"#FF0000" }

my_shapes_to_draw = []
my_shapes_to_draw.push(myrect)


## now this depends on what ur viewer is called, so

annotationState.loadannotations(my_shapes_to_draw) 

