## Saving Annotations:
    annotationState.storeAnnotations()


## Loading Annotations:
First clear the existing annotations in the viewer

    annotationState.clearAnnotations();

Then you will have to create an array of annotation objects

    annotations = [];

    annotation = {
                   id: <AnnotationId>,
                   type: <AnnotationType>, 
                   color: <MarkupColor>,
                   label: <AnnotationLabel>,
                   points: [{x: <XCoord>,y: <YCoord>}, ...]                     
                 };

For a full list of fields return to the annotations.js file. Those fields are being changed. 

Push the annotation to the annotations list

    annotations.push(annotation);

Now to load the annotations to the viewer

    annotationState.loadAnnotations(annotations);