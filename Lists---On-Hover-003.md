/* April 13th 2015 */


.side .md{     background: #000000; }

/***** Begin on:hover list class *****/
/***** Begin on:hover list class *****/

/** This is the master list **/

.side .md ul{

    /**  Occupy entire width  **/
    display: block;
    background: #000000; 
    /**  Remove bullets on lists  **/
    list-style-type: none;
    padding: 4px 0px;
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


/* Changed this from ul:li to ul:hover? */

.side .md ul.ul:hover {
    background: #646161;
    /**  Set starting point of where to measure text alignment AND bullets to inner edge of divs  **/
    list-style-position: inside;
    /**  Gives back bullets as we removed in parent list section  **/
    display: block;
    padding-left: 5px;
}

/** This is the child list: state revealed ** Part 2 **/

.side .md ul:hover ul {
    background: #F2F2F2;
    text-align: left;
    /**  Set starting point of where to measure text alignment AND bullets to inner edge of divs  **/
    list-style-position: inside;
    /**  Gives back bullets as we removed in parent list section  **/
    list-style-type: disc;
    padding: 8px 10px;
    display: block;
}


/***** End on hover list class *****/
/***** End on hover list class *****/

