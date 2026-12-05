# PittPark by MothInc


## Project Overview

PittPark is a web-hosted application that lets University of Pittsburgh commuters search for, view, and book parking spots around campus. The
app is designed for students who commute via any type of vehicle and lets students search for parking spots within a given radius and according to filters such as handicap status. Once the results appear on the screen, the user can view vacancies near them, as well as their features (ex. cost). The user can then click to navigate to the vacancy via Google Maps and reserve the spot via ParkMobile. A summary of key features is below:
- Users can search for parking spots within a given radius of their location (maximum 5 miles)
- Users can add filters to their search, including the handicap status of the spot
- Users can center their search around particular campus buildings they are commuting to
- Users can be redirected to Google Maps for directions to individual spots
- Users can be redirected to ParkMobile to book and pay for their parking spot



## How to Run

The app is deployed via Render. To interact with the application, click on the following link (system might need a minute at first due to cold starts): https://oakland-parking-app-1.onrender.com. The setup instructions for local development are below.


Starting the server:
1. cd server
2. python -m venv/bin/activate
3. pip install -r requirements.txt
4. cp .env.example .env
5. python run.py

Starting the frontend:
1. cd client
2. npm install
3. cp .env.example .env
4. npm run dev


## Tech Stack Summary

| Layer | Technology | Justification |
|---|---|---|
| Languages | Python (server), SQL (DB), HTML, CSS, TypeScript (UI) | Python is very efficient for working with data, making it useful for our filtering and searching. SQL has very efficient data retrieval, which will make queries of large parking data sets quicker. HTML, CSS, and TypeScript are very compatible with modern web browsers, making them an easy front end language choice. |
| Frontend | Render (hosting) | Render has very simple integration with GitHub and allows for seamless deployment.
| Backend | Python (language) and Flask (framework). | Python is a simple high level language that will be helpful to develop simple search algorithms and data maintenance with. Several of our group members have experience with Flask, and it is Python-based, integrating well with our language stack. |
| Database | Supabase | Generous free tier for cloud hosted database. Also allows for SQL queries. |
| APIs/external services | Third party services for booking (ParkMobile) and navigating (Google Maps) | Necessary for our redirection system to direct the user to a booking or GPS directions service |

## Team Members and Contributions

Dev - Primary frontend developer; Dev built the entire frontend in HTML, CSS, and TypeScript

Nile - Completed much of the PR reviews and worked with the diagram team to plan and build much of our architectural diagrams

Rohan - Developed the script that simulates parking vacancy API data that is crucial to our system

Kyu - Developed the CI pipeline and worked with the diagram team, especially on the deployment diagram

Siddharth - Developed the server logic that uses user input and parking vacancy data to generate results for the frontend

Nick - Integrated the scripts and files into a working and deployed application; approved PRs and kept documentation updated



## Architecture

![Subsystem decomposition](docs/subsystem-decomposition.png)
![Deployment diagram](docs/deployment-diagram.png)




