When editing or adding a column based on the values in another column it is important to distinguish between a null value and a populated cell. Many scripts used for these types of edits include if/then/else statements to account for this distinction. 

## Edit column -> Add column based on this column  

Adding columns that are dependent on other column values with Jython/Python:  
``if value is not None:  `
    `return "[insert value]"   `
`else:  `
    `return None``  

## Edit cells -> Transform
Concatenating one column into another column with added strings between cell values. 
`if(isNull(cells["_column1_"]), null ,"Added text " + cells["_column1_"].value) + if(isNull(cells["_column2_"]), " ","Added text 2" + cells["_column2_"].value)`

Breakdown:  
* if(isNull(cells["_column1_"]) <- looking for null values in column1  
* , null, <- if cell in column1 is null, make value null  
* "Added text " + cells["_column1_"].value) <- if cell in column1 is populated, make value "Added text" + the existing value  
* +if (isNull(cells["_column2_"]) <- add information from column2 using the same process to check and act on null values  
* .....
