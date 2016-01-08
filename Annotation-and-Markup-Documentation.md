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