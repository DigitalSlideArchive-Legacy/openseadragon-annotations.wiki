## Saving Annotations:
    annotationState.storeAnnotations()


## Loading Annotations:
First clear the existing annotations in the viewer

    annotationState.clearAnnotations()

Then you will have to create an array of annotation objects

    annotations = [
                    {
                      id: <AnnotationId>,
                      type: <AnnotationType>, 
                      color: <MarkupColor>,
                      label: <AnnotationLabel>,
                      points: [{x: <XCoord>,y: <YCoord>}, ...]                     
                    },
                    .
                    .
                  ]

For a full list of fields return to the annotations.js file. Those fields are being changed. Now to load the annotations:

    annotationState.loadAnnotations(annotations)

Annotationstate.storeAnnotations()

This returns a list of dictionaries, each dictionary is a markup object that consists of all the necessary metadata and properties; the only ones that are critical are type: Which is circle, rect, polygon, polyline ,and the list of points

Points are stored as a LIST of dictionaries of x,y [ { x: #, y: # }, {x:#, y:#} ] The only confusing thing here is that the X/y values are stored in OSD convention, which is basically a number scaled ot the maximum X dimension...

annotationState.clearAnnotations() removes the currently loaded "stuff"

finally, annotationState.loadAnnotations() will take an array of objects as described above. Of note, you can actually create your own annotations from scratch as long as you follow the proper formula, which is quite basic, at least to start

So to create a rectangle that is in the upper corner of the document, you would do

myrect = { type: 'rect', points: [ {x:0.25,y:0.25}, {x:0.35,y:0.35} ], color:"#FF0000" }

my_shapes_to_draw = [] my_shapes_to_draw.push(myrect)

now this depends on what ur viewer is called, so

annotationState.loadannotations(my_shapes_to_draw)
