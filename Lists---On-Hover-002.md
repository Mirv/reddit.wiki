/*  4/8/15  */
/** Working separation of the upper list and lower list to handle different formats **/



/***** End on hover list class *****/
/***** End on hover list class *****/

/** This is the master list **/

.side .md ul{

    /**  Occupy entire width  **/
    display: block;
    background: #000000; 
    /**  Remove bullets on lists  **/
    list-style-type: none;
    padding-left:0;
    text-align: center;
    color: #999999;
}


/*** This is the child list: state pre-revealed ***/

.side .md ul ul{
    /**  Hides child list **/
    color: #000000;
    text-align: left;
    display: none;
}


/** This is the child list: state revealed ** Part 1 **/

.side .md ul.li:hover {
    background: #646161;
    padding-left: 20px;
    /**  Set starting point of where to measure text alignment AND bullets to inner edge of divs  **/
    list-style-position: inside;
    /**  Gives back bullets as we removed in parent list section  **/
    display: block;
}

/** This is the child list: state revealed ** Part 2 **/

.side .md ul:hover ul {
    background: #F2F2F2;
    text-align: left;
    padding-left: 20px;
    /**  Set starting point of where to measure text alignment AND bullets to inner edge of divs  **/
    list-style-position: inside;
    /**  Gives back bullets as we removed in parent list section  **/
    list-style-type: disc;
    display: block;
}

/***** End on hover list class *****/
/***** End on hover list class *****/



