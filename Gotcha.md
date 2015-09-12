**AppleScript doesnt like importing other applescripts that import the importing applescript**  

A <- imports <- B  
B <- imports <- A  

this creates a loop of calls that creates a cpu halt, so try to avoid this.  

One soloution to avoid this, is to create more applescripts that indirectly points to eachother, like:

A <- imports <- B  
B <- imports <- C  
C <- imports <- A    
 
This works!!!