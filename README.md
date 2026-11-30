# draftout-stats

A web app for exploring Draftout match history and goal category statistics by player.

## The Problem

The current [Draftout statistics page](https://draftout.olavmc.com/) doesn’t show enough detail about an individual player’s performance. It’s difficult to see which goal categories they encounter and complete, or to explore their match and goal history.

Draftout Stats aims to make that information easier to explore.

## How It Works

Enter a Draftout username to load the player’s competitive match history and category statistics. The app fetches match data from Draftout, samples up to 30 matches for category counts, and reads goal categories from a Supabase PostgreSQL database. Select a match to view its goal completion history.

![Draftout Stats system diagram](docs/flowchart.png)

## Tech Stack

- **Frontend:** React, JavaScript, Vite
- **Backend:** Python, Flask, Flask-CORS
- **Database:** Supabase PostgreSQL, accessed with psycopg
- **External data:** Draftout match and match detail endpoints

## Setup and Run

### Prerequisites

- Git
- Python 3
- Node.js and npm
- A Supabase PostgreSQL database with a `public.goals` table containing `goal_id` and `category` columns, with data from backend/data
- On Ubuntu, install the venv package for your Python version if needed (for example, `sudo apt install python3.14-venv`).

### 1. Clone the repository

```bash
git clone https://github.com/ai-ay-08/draftout-stats.git
cd draftout-stats
```

### 2. Configure the database connection

Copy the example environment file and add your Supabase connection URL:

```bash
cp .env.example .env
```

Edit `.env` and set `DATABASE_URL` to your Supabase PostgreSQL connection string.

### 3. Install and start the backend

In a terminal:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
set -a
source ../.env
set +a
python3 app.py
```

The backend runs at `http://127.0.0.1:5000`.

### 4. Install and start the frontend

In a second terminal, from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite in your browser.

### Example

Enter `Snakezy` in the username field and select **Submit**.

The app displays Snakezy’s competitive match history and category statistics for a sample of up to 30 matches. Selecting a match shows its goal completion history. Exact matches and counts are fetched live from Draftout and depend on the database contents.

## Roadmap

- [x] Set up the React, Flask, and PostgreSQL structure
- [x] Research ways to access Draftout data
- [x] Design the PostgreSQL database structure
- [x] Implement username input
- [x] Access the Draftout API and fetch data
- [x] Display data based on user input
- [x] Display game history and goal differential for each game
- [x] Determine how to categorize player playstyles
- [x] Calculate player playstyle based on goal category
- [ ] Determine how to compare player performance with the global average
- [ ] Find examples of effective statistics page frontends
- [ ] Research UI libraries
- [ ] Find examples of player statistics
- [ ] Build a basic UI
- [ ] Calculate player skill compared with the global average for each goal
- [ ] Optionally improve the UI

## Demo

[Watch the video walkthrough](<https://drive.google.com/file/d/1AlcfsjtTpqrm0YX2IpmXJUYCEw0e4_dd/view?usp=sharing>)