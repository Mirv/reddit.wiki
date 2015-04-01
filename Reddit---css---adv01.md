/** Tasks
 *  Set parent list properties for background to same color regardless of state
 *  Assign rest of borders to lists (top / bottom / sides)
 *  Find better colors?
 *  
 **/
.side{
   background: #ffffff
}

.side .md {
   background: #dfd8d8
}

/** This is the master list **/
.side .md ul{
    text-align: center;
    /**  Remove bullets on lists  **/
    list-style-type: none;
    padding-left:0;
    /**  Occupy entire width  **/
    display: block;
    background: #9c9797
}

/** This is the child list **/
.side .md ul ul{
    text-align: left;
    /**  Set text alignment AND bullets to inner edge of divs  **/
    list-style-position: inside;
    padding-left: 10px;
    /**  Gives back bullets as we removed in parent list section  **/
    list-style-type: disc;
    /**  Hides child list **/
    display: none;
    visibility:  none;
}

.side .md  ul:hover ul,
.side .md  ul:hover {
    display: block;
    visibility:  visible;
    padding-left: 10px;
    background: #c8c2c2
}
