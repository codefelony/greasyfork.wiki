### Google Homepage/Searchpage Syntax Examples

`$g("#gbar"); // Grab the links bar`

`$g("id('gbar')"); // Grab the links bar`

`$g("//*[@id='gbar']"); // Grab the links bar`

`$g("//a | //cite" , {del:true}); // Deletes all links`

`alert('Head element text:\n'+$g("//head", {type:2})); // Alerts the text of the head element`

`alert('Number of span elements: '+$g("count(//span)", {type:1})); // Alerts the number of span elements`

`$g(".gac_m .gl .s .r #ghead #user #footer", {del:true}); // Removes a bunch of stuff on a search page`