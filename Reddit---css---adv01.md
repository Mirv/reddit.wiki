.side{
   background: #ffffff
}

.side .md {
   background: #dfd8d8
}

.side .md ul{
    text-align: center;
    list-style-type: none;
    padding-left:0;
    display: block;
    background: #9c9797
}

.side .md ul ul{
    text-align: left;
    list-style-position: inside;
    /*  Padding value not taking */  
    background: #ffffff
    padding-left: 10px;
    list-style-type: disc;
    display: none;
    visibility:  none;
    margin: 10px 0 10px;
}

.side .md  ul:hover ul,
.side .md  ul:hover {
    display: block;
    visibility:  visible;
}
