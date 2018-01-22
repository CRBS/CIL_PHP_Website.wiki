### Description
The addthis widget (http://www.addthis.com/) makes our content shareable with just one click over 220 social media website.

### Technical details
##### Code locations
Header - cil_header4.php

Javascript in the PHP - cil_inner_social_media.php

##### Open Graph Metadata tags in the header
```
<meta property="og:title" content="The Cell: An Image Library - Image CIL:7756" />
<meta property="og:description" content="&quot;Disruption of Microtubules with Nocodazol\nU2OS human osteosarcoma cells were transduced with 'Cellular Lights' Actin-RFP (Actin-red fluorescent protein) and Cellular Lights MAP4-GFP (MAP4-green fluorescent protein) and imaged the nex..." />
<meta property="og:image" content="https://cildata.crbs.ucsd.edu/media/thumbnail_display/7756/7756_thumbnailx512.jpg" />
<meta property="og:image:width" content="512" />
<meta property="og:image:height" content="512" />
<meta property="og:url" content="http://flagella.crbs.ucsd.edu/images/7756"/>    
```
Note: You must provide the width and height. Otherwise, the image will not show up on the first click. It's because the website like the Facebook will need to cache the image and figure out the dimensions. Without the dimensions provided, the image won't show up on the first try. But after the first try, the image will show up. This problem has been fixed by only using the 512x512 images.

##### Javascript in cil_inner_social_media.php
```
<div class='addthis_toolbox addthis_default_style'>
        <a class='addthis_button_email'></a>
        <a class='addthis_button_linkedin'></a>
        <a class='addthis_button_stumbleupon_badge' su:badge:style='4' su:badge:width='20px'></a>
        <a class='addthis_button_facebook'></a> 
        <a class='addthis_button_tweet'></a>&nbsp;&nbsp;&nbsp;&nbsp;
        <a class='addthis_counter addthis_pill_style'></a>
        
        <script src="http://s7.addthis.com/js/250/addthis_widget.js#pubid=orloff" type="text/javascript">
                  

        </script>
        <script type='text/javascript'>
        var addthis_config = {"data_track_clickback":true,ui_language: "en"};
        var addthis_share = {
   url: "http://flagella.crbs.ucsd.edu/images/7756",
   title: "The Cell: An Image Library - Image CIL:7756",
   description: "&quot;Disruption of Microtubules with Nocodazol\nU2OS human osteosarcoma cells were transduced with 'Cellular Lights' Actin-RFP (Actin-red fluorescent protein) and Cellular Lights MAP4-GFP (MAP4-green fluorescent protein) and imaged the nex...",
   media: "https://cildata.crbs.ucsd.edu/media/thumbnail_display/7756/7756_thumbnailx512.jpg"
};
      </script>
        </div>
```

Note: The description might contain the invalid character format for the javascript. The current website has to to do some filtering in order to make it work.

