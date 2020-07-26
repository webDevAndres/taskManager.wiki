# Welcome to the taskManager wiki!

This page will explain how the code works for this project.
## The HTML
**code:**
[`<meta charset="UTF-8">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta)
[`<meta name="viewport" content="width=device-width, initial-scale=1.0">`](https://www.w3schools.com/html/html_responsive.asp)
[`<title></title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title)
[`<link rel="stylesheet" href="style.css">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link)
[`<script></script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
[`disabled`](https://www.w3schools.com/tags/att_input_disabled.asp)
***

 The Html for this app contains a text box for the user to enter a tasks. Below this is a list of buttons that do various functions. There is also a textarea that will be used to display the tasks that have been entered.

## The JavaScript
**code**:
[`use strict`](https://www.w3schools.com/js/js_strict.asp)
[`Function Expression`](https://developer.mozilla.org/en-US/docs/web/JavaScript/Reference/Operators/function)
[`if else conditional statement`](https://www.w3schools.com/js/js_if_else.asp)
[`Js Best Practices`](https://www.w3schools.com/js/js_best_practices.asp)
[`JS Style guide`](https://www.w3schools.com/js/js_conventions.asp)
[`localStorage property`](https://www.w3schools.com/jsref/prop_win_localstorage.asp)
[`getItem() method`](https://www.w3schools.com/jsref/met_storage_getitem.asp)
[`return`](https://www.w3schools.com/jsref/jsref_return.asp)
[`split() method`](https://www.w3schools.com/jsref/jsref_split.asp)
[`sort() method`](https://www.w3schools.com/jsref/jsref_sort.asp)
[`reverse() method`](https://www.w3schools.com/jsref/jsref_reverse.asp)
[`map() method`](https://www.w3schools.com/jsref/jsref_map.asp)
[`session property`](https://www.w3schools.com/jsref/prop_win_sessionstorage.asp)
***

The Javascript for this web application contains a $ function that returns the element with the id that is passed to the function as a parameter. 

To get this started two global variables need to be declared so that they can be used and updated by the functions of the application. The tasks global variable will initialize an empty array. The sortDirection global variable will contain the direction that the tasks will be sorted in.

The displayTaskList function expression will updated the textarea to display the current tasks. The first thing this function does is check to see if there are any tasks in the tasks array and if there are none then it checks the `localStorage property` by using the `getItem() method` to retrieve an item called "tasks" or provide the default value of an empty string. Then the storage variable is checked for tasks, if there are tasks in the storage variable then use the `split() method` of the string object to separate the strings at the pipe character and store the resulting array in the global tasks variable.
Next, the function contains the code to sort the array and capitalize the first letter of each tasks. It does this by checking to see if there are any elements in the tasks array, and if there are elements then check the sort direction. If the sortDirection is equal to "ASC" then use the array's `sort() method` on the tasks array, otherwise the sortDirection will be equal to "DESC" so use the array's `reverse() method` to change the sort order of the tasks array.
Next, the first letter of each tasks needs to be capitalized. This is accomplished by using the `map(function(value){}) method` of the tasks array to pass a function that gets the first letter of the task and capitalize it.
Finally, the function used the newline character to convert the array back to a string or return an empty array and set the focus back to the task text box. In addition to displaying the tasks, this function also checks to see if there is a name stored in the `session property` of the window object or return an empty string. 

At the bottom of the file, the window.onload function attaches the event handlers to the events.