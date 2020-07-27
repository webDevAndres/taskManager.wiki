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
[`setItem()`](https://www.w3schools.com/jsref/met_storage_setitem.asp)
[`substring() method`](https://www.w3schools.com/jsref/jsref_substring.asp)
[`toUpperCase`](https://www.w3schools.com/jsref/jsref_touppercase.asp)
[`logical NOT (!)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_NOT)
[`splice() method`](https://www.w3schools.com/jsref/jsref_splice.asp)
[`join() method`](https://www.w3schools.com/jsref/jsref_join.asp)
[`filter() method`](https://www.w3schools.com/jsref/jsref_filter.asp)
[`toLowerCase() method`](https://www.w3schools.com/jsref/jsref_tolowercase.asp)
[`indexOf() method`](https://www.w3schools.com/jsref/jsref_indexof.asp)



***

The Javascript for this web application contains a $ function that returns the element with the id that is passed to the function as a parameter. 

To get this started two global variables need to be declared so that they can be used and updated by the functions of the application. The tasks global variable will initialize an empty array. The sortDirection global variable will contain the direction that the tasks will be sorted in.

The displayTaskList function expression will updated the textarea to display the current tasks. The first thing this function does is check to see if there are any tasks in the tasks array and if there are none then it checks the `localStorage property` by using the `getItem() method` to retrieve an item called "tasks" or provide the default value of an empty string. Then the storage variable is checked for tasks, if there are tasks in the storage variable then use the `split() method` of the string object to separate the strings at the pipe character and store the resulting array in the global tasks variable.
Next, the function contains the code to sort the array and capitalize the first letter of each tasks. It does this by checking to see if there are any elements in the tasks array, and if there are elements then check the sort direction. If the sortDirection is equal to "ASC" then use the array's `sort() method` on the tasks array, otherwise the sortDirection will be equal to "DESC" so use the array's `reverse() method` to change the sort order of the tasks array.
Next, the first letter of each tasks needs to be capitalized. This is accomplished by using the `map(function(value){}) method` of the tasks array to pass a function that gets the first letter of the task and capitalize it. The first letter is obtained by using the `substring() method` to get the first letter and store that in a variable called first. Then, the remaining characters are obtained the same way but instead of choosing a starting and ending point, just a starting point is declared and stored in a variable called remaining. Finally, the `toUpperCase() method` is used to capitalize the string then concatenate it with the remaining variable.

Finally, the function used the newline character to convert the array back to a string or return an empty array and set the focus back to the task text box. In addition to displaying the tasks, this function also checks to see if there is a name stored in the `session property` of the window object or return an empty string.

The addToTaskList function adds a task to the task list. This function first get the element with the id of task and stores it in a variable. Then it checks to see if the value is empty, if it is an alert pop up will ask the user to enter a task. If the task value is not empty use the `push method` of the array to add the task value to the end of the tasks array. This function will also update the localStorage item with a string separated by the pipe character that contains the updated task list. Finally, the task text box is cleared and the list is reloaded with the new list.

The clearTaskList function will clear the tasks array, localStorage item and reload the cleared list. This function just sets the length of the tasks array to 0, tasks item in localStorage to an empty string and finally calls the displayTaskList function.

The deleteTask function deletes an individual task by prompting the user to choose the index of the task they want to delete. This is accomplished by getting the index the user enters and running the `parseInt method` to convert the string to a number. Then this function uses the `isNaN() method` paired with the `logical NOT (!)` to check if entered index is a number. If it is then use the `splice() method` to remove the element between the starting and ending positions, then use the `join() method` and the pipe character to convert the array into a string and updated the localStorage value with the string and re-display the updated list by calling the displayTaskList() function.

The toggleSort function will control the direction of the list. This function starts by comparing the current sortDirection with with the string value "ASC". If the sortDirection is equal to "ASC" then change then return "DESC" otherwise return "ASC". This allows the user to toggle the sort direction. In the displayTaskList() function the sortDirection is used to apply the `sort()` and `reverse()` method to the tasks array to change the direction.

The setName() function sets the name for the task list. This is done by prompting the user to enter a name that will be stored in variable and passed to the `sessionStorage` by using the `setItem() method`. Just like the other functions after this function has completed its purpose it will call the displayTaskList() function to re-load the list.

The importantTasks() and the filterTasks() function work together to filter out tasks that contain the keyword "important!". The filterTasks() function uses the filter method of the array object to create an array filled with all array elements that pass a test through the provided function; in this case the importantTasks() function. The important tasks function takes a parameter called element. This function calls the `toLowerCase() method` then uses the `indexOf() method` to return an index containing the position of "important!" or -1 if it doesn't find "important!". Then if index is greater than -1 return true if not return false. All the elements that pass the test will be stored in the filtered variable. Then the `join() method` is used to create a string and set the string as the value of the task list.


At the bottom of the file, the window.onload function attaches the event handlers to the events.