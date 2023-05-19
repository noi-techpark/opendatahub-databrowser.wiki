This wiki page will explain how to use the **Basic Search** and the **Filter** functionalities.
# Basic Search
The Basic Search will find the input text inside the "Title" and "Description" columns.

# Filter
This feature enables to have custom filtering. <br> 
Note that you can insert more filters and they will work on top of each other. You can eliminate one filter at the time or reset all the filters at once.
### Step 1
Choose the attribute you want to apply the filter to. You will find a dropdown menu with all the available options for that specific dataset.
Note that depending on the type of the attribute the filter value type will change. For example the attributes: `Source State` and `Open Data Hub State` are boolean and accept `true `and `false `values. `Edited` is a date. `Languages `and `PublishedOn `are arrays and so on. 
### Step 2
Choose what type of filter you want to use:
* **equal to**: All the entries with a 100% match
* **not equal to**: All the entries that have NOT a 100% match
* **greater than**: All the entries with a greater value than the input value, can also be applied to text (a is greater than b)
* **greater or equal**: All the entries with a greater value or are equal to the input value, can also be applied to text (a is greater than b)
* **less than**: All the entries with a lesser value than the input value, can also be applied to text (b is less than a)
* **less or equal**: All the entries with a lesser value or are equal to the input value, can also be applied to text (b is less than b)
* **is null**: All the entries that do NOT have any value for the chosen attribute
* **is not null**: All the entries that have a value for the chosen attribute
Can only be used if the attribute chosen is an array:
* **includes**: All entries with a 100% match inside an instance of the array
* **not includes**: All the entries that have NOT a 100% match inside an instance of the array
### Step 3
Insert the filter value and check that the type of the input you insert is compatible with the type of the attribute.