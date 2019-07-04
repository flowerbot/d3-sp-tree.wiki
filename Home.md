Links of interest:

http://www.jdawiseman.com/papers/trivia/character-entities.html

https://jsonformatter.org/

This traverses a SharePoint - the root site info is hard coded just because I liked not having to use <form> tags to get access to _spPageContextInfo.  

It also uses a slightly modified version of promise-polyfill.js so it works in IE11 without react/typing.

The generated data includes level and Parent information so that children can be arranged, however imported JSON does not required it, see the sample text file for the bare minimum required (not unlike many other d3 samples out on the interwebs).



