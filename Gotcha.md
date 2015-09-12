**AppleScript doesnt like importing other applescripts that import the importing applescript**  

A <- imports <- B  
B <- imports <- A  

this creates a cpu halt, so try to avoid this