# Nepal Earthquake SQL Agent

This is a small project where I ask questions about Nepal earthquake data in normal English and get answers from a MySQL database.

I type something like "Which district has the highest average poverty rate?". Gemini writes the SQL query, my code runs it on the database, and then Gemini tells me the answer and shows the SQL it used.

## Dataset

Download link: (https://drive.google.com/drive/folders/1z3RKx6EortuI_5RRgloNUjLvnUsBWFlf?usp=drive_link)


## How it works

- The code reads the table and column names from the database and gives them to Gemini in the system prompt, so it knows what is there.
- Gemini has one tool called `run_sql`. I made it so it only accepts a single SELECT, WITH, SHOW, DESCRIBE or EXPLAIN query, and it only gives back 100 rows at most.
- Gemini decides when to call the tool. If the query has an error, the error goes back to Gemini and it tries again.
- At the end it gives a short answer and the final SQL.

I print every query the agent runs in the notebook so I can check it myself.

## How to run it

1. `pip install -r requirements.txt`
2. Start MySQL or MariaDB and make a database called `earthquake`. In my notebook it is localhost, port 3307, user root with no password. Change that in the first cell if yours is different.
3. Put the data in a table called `ne`.
4. Open `nepal_earthquake.ipynb` and run the cells in order. It asks for your Gemini API key when you run it, so the key is not saved in the file.
5. Ask a question with `ask("your question")`.

## Questions I tried

- Which district has the highest severity of earthquake?
- Which district has the highest average poverty rate?
- Which district is top at the vulnerability of the earthquake?

## Problems I found

The table has many rows for each district, one per VDC. For the vulnerability question the agent just sorted the rows, so Achham showed up 5 times with the same number. It did not group by district. I need to tell it in the prompt how to handle district questions.

Some column names have spaces and brackets, like `Hazard (Intensity)`, so they need backticks in MySQL.

The agent can also write a wrong query sometimes, so I read the SQL it shows.

## Things I want to fix

- Use a database user that can only SELECT, not root.
- Add the data loading step so someone else can run it.
- Fix the old retail_store names that are still left in my code.

