Principle: you re-write code to make it work
Objective: have something that keep my code structure and allow to fix code issues where they happen
           Keep single code approach but re-write alternate code needed for user-agent.

Status: focus on js code files, html and css bring other thing to work

user-agent: the value get from the browser’ DOM : window.navigator.userAgent kept as key to alternate implementations.

It’s a backward and forward compatibility effort : what does it mean if a new device is tested and I need to test/validate the ‘new version’... ?

This is a client-side prototype to manage code versions, on the web server its footprint remain minimal, only code files need to be served as simple js resources, no server-side code option taken : everything run on the client in a browser context: at server-side level what may be used is a code source management (like GitHub) where the client-side code is mapped through the use of GitHub - this methodology is in standby but the approach would be to create branches in code for each application version so you target a branch for a specific browser version ?... 

Next: css seem the next application for VH20 : it will allow to focus on css rules for one browser while a css file could be set for another user-agent.

Harder: the HTML code structure itself, div to nav/nav to div : ? Do I start on last html spec or the older one such as html 2.0 where quite all tags still exist ?
Fact: the document has been parsed before I can run a client-side script on the html code.
Mandatory: must run on real long files : the reference is the single-page version of the html spec.
For html? Write it using v2 elements, all divs: then it mean that for a jQuery or bootstrap code you need a code that apply the coding to perform ? And on long content pages... This will introduce the same effect than loading a css later in the body, changes in page font will be visible when applied ? ... this side-effect is worse than not having the possibility to write an onload event (side-effect when loading us code) in page application code...  Its dynamic ? Or too much: the base code will hold div for each “part”, each “part” will have a us code that re-write the html code: attributes, manipulations,...
- need to formulate one document - the base content
- need then to write js code : these 2 points are nowadays coupled when you start a solution! It is going back in programming techniques
- I have a base document with one div with a list of links : for one or several browsers, a step (for sure among several) will be to add a nav around those links... : that’s the kind of programming I’m going to with this approach... +++practice native browser languages ; ——-development productivity ; 000quality : ——-the processing after page parsing , +++after process:the browser loaded only needed code for rendering... 


