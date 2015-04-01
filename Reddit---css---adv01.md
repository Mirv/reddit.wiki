/** Working separation of the upper list and lower list to handle different formats **/

/** Still needs help with padding tests for lower list **/

.side{
   background: #ffffff
}

.side .md {
   background: #dfd8d8
}

/** This is the master list **/
/** This is the master list **/
.side .md ul{

    /**  Remove bullets on lists  **/
    list-style-type: none;
    padding-left:0;
    /**  Occupy entire width  **/
    display: block;
    background: #9c9797
    text-align: center;
}

/** This is the child list: state standard **/
/** This is the child list: state standard **/
.side .md ul ul{
    /**  Hides child list **/
    display: none;
}

/** This is the parent list: state revealed **/

.side .md ul.li:hover {
    background: #646161;
    text-align: left;
    padding-left: 10px;
    /**  Set starting point of where to measure text alignment AND bullets to inner edge of divs  **/
    list-style-position: inside;
    /**  Gives back bullets as we removed in parent list section  **/
    display: block;
}

/** This is the child list: state revealed **/
.side .md ul:hover ul {
    background: #c8c2c2;
    text-align: left;
    padding-left: 10px;
    /**  Set starting point of where to measure text alignment AND bullets to inner edge of divs  **/
    list-style-position: inside;
    /**  Gives back bullets as we removed in parent list section  **/
    list-style-type: disc;
    display: block;
}


