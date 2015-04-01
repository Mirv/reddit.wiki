http://www.reddit.com/r/csshelp/comments/282c33/hide_list_elements/

/*Sidebar Graphic*/
.side {
    padding-top: 1px;
    padding-right: 1px;
    }

.content .author:before, .commentarea .author:before {
    width: 22px;
    height: 40px;
    display: inline-block;
    background-repeat: no-repeat;
    background-image: url(%%ffxi-flags%%);
    background-position: -9999px -9999px;
    vertical-align: middle;
    margin-right: 3px;
    margin-top: -20px
    }

.author:hover:after {
    text-decoration: none !important;
    position: absolute;
    /*display: block;*/
    z-index: 1000;
    width: 250px;
    padding: 5px;
    border: 1px solid #333;
    background-color: #FFF;
    text-align: center;
    font-size: 10px;
    font-weight: normal;
    margin-left: 5px;
    margin-top: 5px;
    color: black
    }


.flair-flag-bastok, .flair-flag-sandy, .flair-flag-windy {
    height: 1.4em;
    margin-top: 3px;
}

.flair-flag-bastok:before {
    width: 22px;
    height: 20px;
    display: inline-block;
    float: left;
    position: relative;
    top: -3px;
    margin-right: 3px;
    background-repeat: no-repeat;
    background-image: url(%%ffxi-flags%%);
    content: "";
    width: 20px;
}

.flair-flag-sandy:before {
    width: 20px;
    height: 20px;
    display: inline-block;
    float: left;
    position: relative;
    top: -3px;
    margin-right: 3px;
    background-repeat: no-repeat;
    background-image: url(%%ffxi-flags%%);
    content: "";
}

.flair-flag-windy:before {
    width: 20px;
    height: 20px;
    display: inline-block;
    float: left;
    position: relative;
    top: -3px;
    margin-right: 3px;
    background-repeat: no-repeat;
    background-image: url(%%ffxi-flags%%);
    content: "";
}

.flair-flag-bastok:before {
    background-position: 0px 0px;
}

.flair-flag-sandy:before {
    background-position: -60px 0px;
}

.flair-flag-windy:before {
    background-position: -30px 0px;
}

/* Notification at the top */
/* This concept was originally developed by redditor jamt9000 */
.content {
    margin-top: 55px
    }
.pagename {
    font-size: 12pt
    }
.titlebox form {
    position: static
    }
.titlebox .usertext-body .md ol {
    width: 60%;
    background-image: url(%%seek%%);
    background-position: 4px 4px;
    background-repeat: no-repeat;
    background-color: #EFF7FF;
    border: 1px solid orange;
    position: absolute;
    top: 190px;
    left: 20px;
    z-index: 50;
    margin: 0;
    padding: 4px;
    padding-left: 30px;
    list-style: none;
    display: block;
    white-space: nowrap;
    overflow: hidden;
    color: black;
    }
.titlebox .usertext-body .md ol li {
    margin: 3px
    }

a[href*="weekly_screenshot"].title:link {  
color: #E2A000 !important
}   
a[href*="weekly_screenshot"].title:visited {  
color: #E29000 !important   
}  

a[href*="meta_"].title:link {  
color: #D00000 !important
}   
a[href*="meta_"].title:visited {  
color: #B00000 !important   
}  

.titlebox .usertext .md > h1 {
    background-color: #3E4464;
    color: #66B9FF;
    padding: 2px 5px;
   -moz-border-radius: 5px;
   -webkit-border-radius: 5px;
    }


 #header {
    border-bottom: 1px solid #6b2e16;
    background-image: url(%%ffxi-new-bg%%);
    background-position: center;
    height: 185px;
    background-repeat: no-repeat
    } 
.content{
    margin:40px 5px 0px 5px
}

ul.tabmenu
{
    background-color: #EFF7FF;
    border:1px solid #aaa;
    bottom: 0;
    left:250px;
    border-radius:5px;
    border-radius:5px;
    border-radius:5px;
    z-index:9999;
    font: normal x-small verdana,arial,helvetica,sans-serif;
}

#header-bottom-left { position: absolute; bottom: 0; }


ul.tabmenu li
{
    padding:4px 0px;
    z-index:9999;
    color:#369;
}

ul.tabmenu:after
{
    clear:both
}

ul.tabmenu li a,ul.tabmenu li.selected a
{
    background-color:transparent;
    border:0;
    color:#369;
    text-shadow:0 1px 0 #fff;
    font-weight:normal
}

ul.tabmenu li.selected a
{
    color:#369;
    font-weight:bold
}

ul.tabmenu.formtab
{
    top:250px;
    bottom:270px;
    display:block;
    padding-left:10px;
    font-size:larger;
    z-index:9999;
    left: 670px;
    width: 510px
}

.res-nightmode #header-bottom-left { background: transparent !important; }

/* Show notice for un-flaired users */
.side .tagline a:first-child + a:after {
    content: "Add your character name and server!";
    position: fixed;
    z-index: 9999;
    font-size: larger;
    right: -10px;
    bottom: -10px;
    border-left: 1px solid #5F99CF;
    border-top: 1px solid #5F99CF;
    padding: 5px;
    padding-right: 15px;
    padding-bottom: 15px;
    background-color:#c7def7 !important;
    border-radius: 10px;
    -moz-border-radius: 10px;
    -webkit-border-radius: 10px;
}

.flairselector h2::after {
    content: ' (In the text box, enter your Character Name and Server)';
    white-space: normal;
}

#link-desc:after,#text-desc:after
{
     display:block;margin-top:1em;
     font-weight:bold;content:"New or returning player to Final Fantasy XI and have a question? Read our FAQ (link at top of subreddit)."
}

.linkflairlabel,.entry .title .linkflair.linkflair-official
{
    color:black;
    border:1px solid #02C11D;
    padding-left:1px;
}

a[href="#s"] {
    display: inline-block;
    background: lightgrey !important;
    color: black !important;
    cursor: text;
}
a[href="#s"]::after {
    content: attr(title);
    background: black !important;
    color: black !important;
    visibility: visible;
    border-radius: 3px;
    padding: 0 3px;
    margin-left: 5px;
}
a[href="#s"]:hover::after, a[href="#s"]:active::after {
    color: white !important;
}

/* Remind people to subscribe */

.loggedin:not(.subscriber) > .content:before {
    content: 'Not subscribed to the subreddit? Click subscribe on the right to become a reader of /r/ffxi';
    display: block;
    padding: 6px;
    margin-bottom: 10px;
    margin: 0px 0px 6px 0px;
    background: #C43939;
    font-size: 14px;
    border: 1px solid  !important;
    color:#fff;
    border-color: #3f76b7;
    text-shadow: 0 1px 0 #000;
    background-image: -moz-linear-gradient(top,#5384be  ,#3f76b7  );
    background-image: -ms-linear-gradient(top,#5384be  ,#3f76b7  );
    background-image: -o-linear-gradient(top,#5384be  ,#3f76b7  );
    background-image: -webkit-linear-gradient(top,#5384be  ,#3f76b7  );
    background-image: linear-gradient(to bottom,#5384be  ,#3f76b7  );
}


/* Reskin the Sub / Unsub button */
.fancy-toggle-button .active {
    padding: 1px 8px;
    background-image: none !important;
    outline: none !important;
    border: 0px;
    border-radius: 2px;
    color: #fff;
    text-transform: capitalize;
    font-weight: bold;
    font-size: 14px;
    font-family: arial, sans-serif!important;
    line-height: 26px;
    cursor: default;
}   

.fancy-toggle-button .add {
    background-color: #53a93f;
    border-top: 2px solid #53a93f;
    border-bottom: 2px solid #53a93f;
    -webkit-box-shadow: 0 1px 0 #e2e0e0;
    box-shadow: 0 1px 0 #e2e0e0;    
}

.fancy-toggle-button .add:hover {
    background-color: #8BED61;
    border-top: 2px solid #65b045;
    border-bottom: 2px solid #4c8534;
    -webkit-box-shadow: none;
    box-shadow: none;
    text-decoration: none;
}

.fancy-toggle-button .add:active {
    background-color: #3e802f;
    border-top: 2px solid #2f6124;
    border-bottom: 2px solid #3e802f;
    -webkit-box-shadow: none;
    box-shadow: none;
    }

/* Unsub */
    .fancy-toggle-button .remove {
    background-color: #fff;
    border: 1px solid #d4d4d4;
    -webkit-box-shadow: 0 1px 0 #e2e0e0;
    box-shadow: 0 1px 0 #e2e0e0;
    font-size: 9px;
    line-height: 16px;
    color: #737373;
}

.fancy-toggle-button .remove:hover {
    background-color: #fff;
    color: #333;
    border-bottom-width: 2px;
    border-color: #bababa;
    text-decoration: none;
}

.fancy-toggle-button .remove:active {
    background-color: #e5e5e5;
    border-color: #a7a7a7;
    border-top-width: 2px;
    color: #333;
} 

.side h2 {
    text-transform: uppercase;
    background-color: #3E4464;
    color: #C9E6FF;
    padding: 2px 5px;
   -moz-border-radius: 5px;
   -webkit-border-radius: 5px;
}

.side h2+blockquote {
    background: #E9FFE6;
    border: 0;
    margin: 0 0 5px 2px;
    padding: 5px;
    font-size: 11px;
}

.side .md ul ul {
    display: none;
    margin: 0 0 10px;
}

.side .md ul:hover ul,
.md ul ul:hover {
    display: block;
}

.side h3 {
    text-transform: uppercase;
    background-color: #3E4464;
    color: #C9E6FF;
    padding: 2px 5px;
   -moz-border-radius: 5px;
   -webkit-border-radius: 5px;
}

.side h3+blockquote {
    background: #FEF0F0;
    border: 0;
    margin: 0 0 5px 2px;
    padding: 5px;
    font-size: 11px;
}