I didn't see a way to load live content into the lightbox without using an iFrame so I cobbled something together.  Maybe this helps someone, maybe there's a better way.....  

The link  
    `<a href="#the_content" data-url="link-to-source" data-rel="lightcase">Some Link</a>`

The div  
    `<div id="the_content" style="display:none;"></div>`

The script  
    `	jQuery(document).ready(function($) {  
		$('a[data-rel^=lightcase]').lightcase({  
		    onInit: {  
		        rewrite: function() {  
		            $.ajax({  
		                url: $(this).attr("data-url") + '?_=' + new Date().getTime(),  
                        type: 'GET',  
                        success: function(data) {  
		                    $('#the_content').html(data);  
                        }  
                    });  
                }  
            }  
        });  
	});`  