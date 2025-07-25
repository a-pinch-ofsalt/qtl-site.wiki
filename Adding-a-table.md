# Adding a table
[Supabase](supabase.com) stores the QTL and boxplot data. To add tables to the database, please contact Franklin Hiciano through Slack or `fhiciano5@gmail.com` so I can invite you to the organization on Supabase.

## How to add a table in Supabase
1. Projects > qtl-site > Table Editor > New Table
<img width="627" height="363" alt="image" src="https://github.com/user-attachments/assets/45ccf665-fd62-4544-972f-3b2c9588eef9" />

2. Disable Row Level Security (RLS). Not doing so will result in no data when a search is made.
<img width="739" height="720" alt="image" src="https://github.com/user-attachments/assets/79d8e7f3-c4f1-4c37-915c-96371fb78fbf" />

3. `Import data from CSV` > `Save`. Only `.csv` is supported.
<img width="654" height="284" alt="image" src="https://github.com/user-attachments/assets/c21ec2da-e193-4887-a89a-fcc73d2411d2" />

4. Choose one or more columns as an ID. In this case, each unique `variant` and `gene` combination serves as a row ID.

<img width="647" height="283" alt="Screenshot 2025-07-25 171732" src="https://github.com/user-attachments/assets/214b8827-7f85-405a-b3f1-0ba128a8aea1" />

5. Add a name and description
<img width="672" height="197" alt="image" src="https://github.com/user-attachments/assets/2d7758dd-fb98-4f0e-b94f-ac992ca46fe5" />

6. Save

## How to update the website to include the Supabase table
The javascript code automatically reads `<div>`s with id `table-panel` from the HTML and searches for their `data-table` name in Supabase.
1. Edit `index.html`:
Copy this code:
```html
<details>
    <summary>table_name</summary>
    <div class="table-panel" data-table="table_name"></div>
</details>
```
2. Replace both `table_name` with the name of the table in Supabase.
3. Paste the code within this code block
```html
<section id="accordions" style="margin-top:1em;">
...
</section>
``` 

# Resolving issues
## Column has `""`
In this case, you do not have to create a new table. Simply try uploading your `.csv` into the empty table and it should go away.

<img width="160" height="105" alt="image" src="https://github.com/user-attachments/assets/1b1caffa-0824-4041-959b-03a69debe371" />

## Column has incorrect data type
Example error:
> Table K_L_guQTL_cleaned has been created but we ran into an error while inserting rows: invalid input syntax for type bigint: "170.0"
> Do check your spreadsheet if there are any discrepancies.

Unfortunately, Supabase does not indicate which column has the incorrect data type. Open Python in the terminal and run:
```python
import pandas as pd
df = pd.read_csv("your_table.csv")
df.info()
```
This should result in something like:
```
<class 'pandas.core.frame.DataFrame'>
Index: 11364 entries, 0 to 11377
Data columns (total 51 columns):
 #   Column                               Non-Null Count  Dtype  
---  ------                               --------------  -----  
 0   variant                              11364 non-null  object 
 1   gene                                 11364 non-null  object 
 2   mut_pvalue                           11363 non-null  float64
...
```
The `Dtype` indicates the correct data type for that column. Scroll left and right while viewing the table and verify that each column's data type matches. The data type is displayed next to the column name.

<img width="344" height="122" alt="image" src="https://github.com/user-attachments/assets/e873c20c-3e15-4078-bbad-2ee878033183" />

Once you find the column whose data type does not match, `edit column` > `data type` allows changing the columns's data type.