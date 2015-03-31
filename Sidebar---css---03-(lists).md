/* From /r/funny ... will distill more and credit out when I understand what is what

/* Code to add sticky note announcement at the top
 div.content {
     margin-top:50px;
 }
 .titlebox form {
     position: static
 }
.side h3:nth-of-type(1) {
     position:absolute;
     display: block;
     top: 65px;
     left: 0px;
     background-color: #F2F2F2;
     color: #555555;
     text-align: left;
     margin: 30px;
     border-radius: 9px;
     padding: 7px 40px 7px 40px;
     background-repeat: no-repeat;
     background-position:left;
     
 }
end stick code */


/* Change this text to force an update. "gfnfgnxf"
 */

/* make the "give gold" link golden */
.give-gold {color: #9A7D2E !important;}

/**************************/
/*SIDEBAR RULES HOVER BOX!*/
/**************************/
.side {
  padding: 10px;
  margin-right: 0;
  border-top: 0;
  border-right: 0;
  background: #f2f2f2;
  border: 1px solid #e6e6e6;
  -moz-border-radius-bottomleft: 3px;
  -webkit-border-bottom-left-radius: 3px;
  border-bottom-left-radius: 3px;
  list-style-type: none;
  /* Rules */
  /* Announcements */
}

.side .icon-menu a {
  background: transparent;
}

.side .titlebox .leavemoderator, .side .titlebox .flairtoggle, .side .titlebox .leavecontributor-button {
  background: transparent;
  color: #777777;
}

.side .nub {
  background-color: #f1f1f1;
}

.side .spacer {
  background-color: #f1f1f1;
}
.side #search input {
  -webkit-border-radius: 3px;
  -moz-border-radius: 3px;
  -ms-border-radius: 3px;
  -o-border-radius: 3px;
  border-radius: 3px;
}
.side .titlebox form {
  position: static;
}
.side .titlebox h1 a {
  color: black;
}
.side hr {
  border: 0;
  border-top: 1px solid #d9d9d9;
  border-bottom: 1px solid white;
  margin: 10px 0;
}
.side .bottom {
  border-top: 1px solid white;
}
.side table {
  display: block;
  margin-left: 0;
}
.side table thead {
  display: none;
}

.side table tbody tr {
  display: list-item;
}
.side table tbody tr td {
  display: block;
  border: none;
}

.side table tbody tr td:first-child { 
  background: #696969;
  color: #f1f1f1;
  padding: 5px;
  cursor: pointer;
  border: 1px solid #000022;
  border-spacing: 1px;
  border-color: white;
display: none;
}

*/
.side table tbody tr td:first-child:hover, .side table tbody tr:hover td:first-child {
  background: #696969;
}

.side table tbody tr td:last-child {
  display: none;
  color: black; 
  background: #d9d9d9;
  border-top: 0;
  padding: 5px 5px 10px;
}
.side table tbody tr:hover td:last-child {
  display: block;

}
.side h6:nth-of-type(1) {
  position: absolute;
  top: 70px;
  left: 53px;
  background: #222299;
  color: black;
  border: 1px solid #000066;
  border-left: 0;
  border-right: 0;
  height: 24px;
  line-height: 24px;
  text-shadow: 0px 1px 0px #222299;
}

.side h6:nth-of-type(1) a, .side h6:nth-of-type(1) a:visited {
  color: inherit;
}

/******************************/
/*END SIDEBAR RULES HOVER BOX*/


/*--  C.5. Sidebar Collapsible Boxes 
	Details : http://www.reddit.com/r/mindashq/wiki/modules/collapsibleboxes
----*/

/*  Enlist blocks to be seen uncollapsed  */
.side .md > blockquote:nth-of-type(5) > * {
	display: block;
}

/* Collapsing all boxes by default  */

.side .md > blockquote > * {
	display: none;
}

/* generic*/
.side .md > blockquote > h1,
.side .md > blockquote > h2,
.side .md > blockquote > h3,
.side .md > blockquote > h4,
.side .md > blockquote > h5,
.side .md > blockquote > h6 {
	display: block;
	cursor: pointer;
}

.side .md > blockquote a {
	cursor: pointer;
}

.side .md > blockquote:hover > * {
	display: block;
}
/*--  C.5.end Sidebar Collapsible Boxes ----*/