---
tags:
  - cbt/pause
processed: false
image:
---
<%* 
// set the dat to today and the time of creation of the file.
let today = tp.date.now("YYYYMMDDhhmmss");
let path = "/YOUR-PATH-HERE/" // Change YOUR-PATH-HERE to your prefered location
let suffix = " Thought Pause" // Change Thought Pause if you want another suffix of the filename

//Checks if the file that is creates has the name Untitled. 
if (tp.file.title === "Untitled")

	//concat the path to file
	tp.file.move(path + today + suffix);

%>
# Thought
<% await tp.system.prompt("Describe your thought", null, false, true)%>

# Processed Thought
