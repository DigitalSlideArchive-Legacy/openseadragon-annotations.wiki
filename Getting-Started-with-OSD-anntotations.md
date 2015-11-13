Welcome to the openseadragon-annotations wiki!


#Includes


    <script type="text/javascript" src="openseadragon-annotations/annotationState_control_functions.js"></script>
    <script type="text/javascript" src="openseadragon-annotations/mouse_annotator.js"></script>


You'll need the following DIVS for me to attach the annotation controls to:





## Place this code in your $(document).ready  Section


  $("#annotation_dialog").dialog({
            autoOpen: false,
            width: 'auto'
        });
        $("#show_annotator").click(function() {
            $("#annotation_dialog").dialog('open');

            //annotation_setup_code();
            console.log('annotation code loaded');
            return false;
            //come back here
        });


//Now I am creating a new instance of the annotationstate, binding it to a pointer for my OSD viewer, and finally 
//create the toolbar I use for annotations

       var annotationState = window.annotationState = new AnnotationState();
        annotationState.setSeadragonViewer(viewer);
        annotation_setup_code(annotationState);



Target Divs

I am using BOOTSTRAP, so this creates a button that will pop open the show annotator window, and I actually create the modal window and the button behavior above

 <input type="button" id="show_annotator" value="Draw Tools" class="btn btn-small btn-inverse" >


<div id="annotation_dialog"></div>


#Demo
Look at [this simple page](http://www.c-ev.com/osdragon/ZoomToCoordsAndMarkup.html) which has the annotation functionality or [this page](http://cancer.digitalslidearchive.emory.edu/).