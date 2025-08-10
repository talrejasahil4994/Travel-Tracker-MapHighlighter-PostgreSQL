# Travel-Tracker-MapHighlighter-PostgreSQL

->A Node.js, Express, and PostgreSQL web app to track countries you have visited, with an interactive SVG world map.

#Features

->Add countries you have visited by name.
->See your visited countries highlighted on a world map.
->Total count of visited countries.
->Responsive, modern UI with EJS templating and custom CSS.

#Project Structure

Travel Tracker/
├── index.js              # Main Express server
├── package.json          # Project dependencies and scripts
├── public/
│   ├── styles/
│   │   └── main.css      # App styling
│   └── images/
│       └── background.jpg (optional background image)
├── views/
│   └── index.ejs         # Main EJS template with SVG map

#Setup Instructions

1.Clone the repository:
git clone <your-repo-url>
cd "Travel Tracker"

2.Install dependencies:
npm install

3.Set up PostgreSQL:
Create a database named world.
Import your countries.csv into a table called countries (with columns for country_name and country_code).
Create a table visited_countries with a country_code column.

4.Configure database connection:
Edit the index.js file and set your PostgreSQL password and port if needed.

5.Run the app:
node index.js
Visit http://localhost:3000 in your browser.


#Usage

Enter a country name in the input field and click "Add".
The map will highlight visited countries in teal.
The total number of visited countries is shown at the bottom.


#Dependencies
express
ejs
body-parser
pg


#License
ISC
