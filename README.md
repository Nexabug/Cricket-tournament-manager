# Cricket Tournament Manager

A React + Redux Toolkit project focused on mastering state management by building a complete cricket tournament management system.

---

# Goal

Build a system where users can:

* Create teams
* Add players
* Schedule matches
* Update match results
* Generate points tables
* View player statistics
* Filter and search data
* Save data across refreshes

The main objective is to learn Redux Toolkit deeply.

---

# Features

## Team Management

### User Can

* Create Team
* Edit Team
* Delete Team
* View Team Details

### Team Structure

```js
{
  id: "t1",
  name: "India",
  logo: "",
  captain: "Virat Kohli"
}
```

---

## Player Management

### User Can

* Add Player
* Edit Player
* Delete Player
* Assign Player To Team

### Player Structure

```js
{
  id: "p1",
  name: "Rohit Sharma",
  teamId: "t1",
  runs: 0,
  wickets: 0,
  matches: 0
}
```

---

## Match Management

### User Can

* Schedule Match
* Update Match Result
* Mark Match Completed

### Match Structure

```js
{
  id: "m1",
  teamA: "t1",
  teamB: "t2",
  winner: null,
  status: "upcoming"
}
```

---

## Tournament Dashboard

Display

* Total Teams
* Total Players
* Upcoming Matches
* Completed Matches

---

## Points Table

Calculate dynamically from matches.

Columns:

* Matches Played
* Wins
* Losses
* Points

Example:

| Team  | Played | Wins | Losses | Points |
| ----- | ------ | ---- | ------ | ------ |
| India | 5      | 4    | 1      | 8      |

Do not save this directly in Redux.

Generate it using selectors.

---

## Search & Filters

### Teams

* Search by team name

### Players

* Search by player name

### Matches

* Upcoming
* Completed

---

## Favorites

### Favorite Teams

Add / Remove Favorite Teams

### Favorite Players

Add / Remove Favorite Players

---

# Redux Store Structure

```js
{
  teams: {},
  players: {},
  matches: {},
  favorites: {},
  ui: {}
}
```

---

# Slices

## teamSlice

Responsibilities

* Add Team
* Delete Team
* Update Team

Actions

```js
addTeam()
deleteTeam()
updateTeam()
```

---

## playerSlice

Responsibilities

* Add Player
* Delete Player
* Update Player

Actions

```js
addPlayer()
deletePlayer()
updatePlayer()
```

---

## matchSlice

Responsibilities

* Add Match
* Update Match
* Complete Match

Actions

```js
addMatch()
updateMatch()
completeMatch()
```

---

## favoriteSlice

Responsibilities

* Favorite Team
* Favorite Player

Actions

```js
addFavoriteTeam()
removeFavoriteTeam()

addFavoritePlayer()
removeFavoritePlayer()
```

---

## uiSlice

Responsibilities

* Theme
* Filters
* Search

Actions

```js
toggleTheme()
setFilter()
setSearch()
```

---

# Async Redux

Use createAsyncThunk.

Create fake APIs using json-server.

Examples:

* Fetch Teams
* Fetch Players
* Fetch Matches

```js
fetchTeams()
fetchPlayers()
fetchMatches()
```

Handle

* Pending
* Fulfilled
* Rejected

States

```js
{
  loading: false,
  error: null
}
```

---

# Selectors

Create selectors for:

### Total Teams

```js
selectTotalTeams
```

### Total Players

```js
selectTotalPlayers
```

### Upcoming Matches

```js
selectUpcomingMatches
```

### Completed Matches

```js
selectCompletedMatches
```

### Points Table

```js
selectPointsTable
```

### Top Scorer

```js
selectTopScorer
```

### Top Wicket Taker

```js
selectTopWicketTaker
```

Use createSelector whenever possible.

---

# Redux Concepts Covered

## Beginner

* configureStore
* createSlice
* dispatch
* useSelector
* useDispatch

## Intermediate

* Multiple Slices
* Shared Global State
* Action Payloads
* Derived State

## Advanced

* createAsyncThunk
* extraReducers
* createSelector
* Redux Persist
* State Normalization
* Async Data Handling
* Performance Optimization

---

# Folder Structure

```txt
src
|
├── app
│   └── store.js
|
├── features
│   ├── teams
│   ├── players
│   ├── matches
│   ├── favorites
│   └── ui
|
├── pages
│
├── components
│
├── services
│
├── selectors
│
└── hooks
```

---

# Bonus Challenges

Level 1

* Team logos
* Player photos

Level 2

* Net Run Rate Calculation
* Tournament Winner

Level 3

* Multiple Tournaments
* Tournament History

Level 4

* Live Score Simulation
* Real-time Match Updates

---

# Success Criteria

If you complete this project without copying tutorials, you should be comfortable with:

* Redux Toolkit
* Store Design
* Slice Design
* Async Thunks
* Selectors
* Normalized State
* Large Scale React State Management
